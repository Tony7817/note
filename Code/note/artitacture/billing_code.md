# Apple Test Notification

```go
package main

import (
	"bufio"
	"bytes"
	"crypto/ecdsa"
	"crypto/rand"
	"crypto/sha256"
	"crypto/x509"
	"encoding/base64"
	"encoding/json"
	"encoding/pem"
	"errors"
	"flag"
	"fmt"
	"io"
	"math/big"
	"net/http"
	"os"
	"strings"
	"time"
)

const endpoint = "https://api.storekit-sandbox.itunes.apple.com/inApps/v1/notifications/test"

type appStoreConfig struct {
	KeyID      string
	IssuerID   string
	BundleID   string
	PrivateKey string
}

type testNotificationResponse struct {
	TestNotificationToken string `json:"testNotificationToken"`
}

var httpClient = &http.Client{Timeout: 15 * time.Second}

func main() {
	envPathFlag := flag.String("env", "", "path to the .env file containing App Store credentials")
	notificationType := flag.String("type", "TEST", "App Store notificationType to request (e.g. TEST, DID_RENEW)")
	notificationSubtype := flag.String("subtype", "", "optional notificationSubtype to request")
	timeout := flag.Duration("timeout", 15*time.Second, "HTTP timeout for the Apple API request")
	flag.Parse()

	if *timeout <= 0 {
		fmt.Fprintln(os.Stderr, "timeout must be positive")
		os.Exit(1)
	}
	httpClient.Timeout = *timeout

	envPath := *envPathFlag
	if envPath == "" {
		envPath = resolveDefaultEnvPath()
	}

	cfg, err := loadConfig(envPath)
	if err != nil {
		fmt.Fprintf(os.Stderr, "failed to load credentials: %v\n", err)
		os.Exit(1)
	}

	token, err := buildSignedJWT(cfg)
	if err != nil {
		fmt.Fprintf(os.Stderr, "failed to build JWT: %v\n", err)
		os.Exit(1)
	}

	notifType := strings.TrimSpace(strings.ToUpper(*notificationType))
	if notifType == "" {
		fmt.Fprintln(os.Stderr, "notification type is required")
		os.Exit(1)
	}

	resp, err := sendTestNotification(token, notifType, strings.TrimSpace(*notificationSubtype))
	if err != nil {
		fmt.Fprintf(os.Stderr, "failed to trigger test notification: %v\n", err)
		os.Exit(1)
	}

	fmt.Println("Test notification requested successfully.")
	fmt.Printf("Test notification token: %s\n", resp.TestNotificationToken)
}

func resolveDefaultEnvPath() string {
	candidates := []string{"@scripe/.env", "script13/.env", ".env"}
	for _, candidate := range candidates {
		if _, err := os.Stat(candidate); err == nil {
			return candidate
		}
	}
	return candidates[len(candidates)-1]
}

func loadConfig(path string) (appStoreConfig, error) {
	values, err := parseEnvFile(path)
	if err != nil {
		return appStoreConfig{}, fmt.Errorf("load %s: %w", path, err)
	}

	get := func(key string) (string, error) {
		if value := strings.TrimSpace(values[key]); value != "" {
			return value, nil
		}
		return "", fmt.Errorf("missing %s in %s", key, path)
	}

	keyID, err := get("APP_STORE_KEY_ID")
	if err != nil {
		return appStoreConfig{}, err
	}
	issuerID, err := get("APP_STORE_ISSUER_ID")
	if err != nil {
		return appStoreConfig{}, err
	}
	bundleID, err := get("APP_STORE_BUNDLE_ID")
	if err != nil {
		return appStoreConfig{}, err
	}
	privateKey, err := get("APP_STORE_PRIVATE_KEY")
	if err != nil {
		return appStoreConfig{}, err
	}

	return appStoreConfig{
		KeyID:      keyID,
		IssuerID:   issuerID,
		BundleID:   bundleID,
		PrivateKey: strings.ReplaceAll(privateKey, `\n`, "\n"),
	}, nil
}

func parseEnvFile(path string) (map[string]string, error) {
	file, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	defer file.Close()

	values := make(map[string]string)
	scanner := bufio.NewScanner(file)
	for scanner.Scan() {
		line := strings.TrimSpace(scanner.Text())
		if line == "" || strings.HasPrefix(line, "#") {
			continue
		}
		if strings.HasPrefix(line, "export ") {
			line = strings.TrimSpace(line[len("export "):])
		}
		parts := strings.SplitN(line, "=", 2)
		if len(parts) != 2 {
			continue
		}
		key := strings.TrimSpace(parts[0])
		value := strings.TrimSpace(parts[1])
		value = strings.Trim(value, `"'`)
		values[key] = value
	}

	if err := scanner.Err(); err != nil {
		return nil, err
	}
	return values, nil
}

func buildSignedJWT(cfg appStoreConfig) (string, error) {
	privateKey, err := parsePrivateKey(cfg.PrivateKey)
	if err != nil {
		return "", err
	}

	header := map[string]any{
		"alg": "ES256",
		"kid": cfg.KeyID,
		"typ": "JWT",
	}
	now := time.Now().Unix()
	payload := map[string]any{
		"iss": cfg.IssuerID,
		"iat": now,
		"exp": now + 5*60,
		"aud": "appstoreconnect-v1",
		"bid": cfg.BundleID,
	}

	headerJSON, err := json.Marshal(header)
	if err != nil {
		return "", err
	}
	payloadJSON, err := json.Marshal(payload)
	if err != nil {
		return "", err
	}

	unsigned := base64URLEncode(headerJSON) + "." + base64URLEncode(payloadJSON)
	hash := sha256.Sum256([]byte(unsigned))
	r, s, err := ecdsa.Sign(rand.Reader, privateKey, hash[:])
	if err != nil {
		return "", err
	}
	sig := ecdsaSignatureBytes(r, s, privateKey.Params().BitSize/8)

	return unsigned + "." + base64URLEncode(sig), nil
}

func parsePrivateKey(pemString string) (*ecdsa.PrivateKey, error) {
	block, _ := pem.Decode([]byte(pemString))
	if block == nil {
		return nil, errors.New("invalid App Store private key PEM")
	}

	if key, err := x509.ParsePKCS8PrivateKey(block.Bytes); err == nil {
		if ecdsaKey, ok := key.(*ecdsa.PrivateKey); ok {
			return ecdsaKey, nil
		}
		return nil, fmt.Errorf("unexpected private key type %T", key)
	}

	if key, err := x509.ParseECPrivateKey(block.Bytes); err == nil {
		return key, nil
	}

	return nil, errors.New("unable to parse ECDSA private key")
}

func base64URLEncode(data []byte) string {
	return strings.TrimRight(base64.URLEncoding.EncodeToString(data), "=")
}

func ecdsaSignatureBytes(r, s *big.Int, size int) []byte {
	if size == 0 {
		size = 32
	}
	sig := make([]byte, size*2)
	rBytes := r.Bytes()
	sBytes := s.Bytes()
	copy(sig[size-len(rBytes):size], rBytes)
	copy(sig[2*size-len(sBytes):], sBytes)
	return sig
}

func sendTestNotification(token, notifType, notifSubtype string) (*testNotificationResponse, error) {
	payload := map[string]string{
		"notificationType": notifType,
	}
	if notifSubtype != "" {
		payload["notificationSubtype"] = notifSubtype
	}

	body, err := json.Marshal(payload)
	if err != nil {
		return nil, err
	}

	req, err := http.NewRequest(http.MethodPost, endpoint, bytes.NewReader(body))
	if err != nil {
		return nil, err
	}
	req.Header.Set("Authorization", "Bearer "+token)
	req.Header.Set("Content-Type", "application/json")

	resp, err := httpClient.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()

	respBody, err := io.ReadAll(io.LimitReader(resp.Body, 1<<20))
	if err != nil {
		return nil, err
	}

	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("apple api error %s: %s", resp.Status, strings.TrimSpace(string(respBody)))
	}

	var result testNotificationResponse
	if err := json.Unmarshal(respBody, &result); err != nil {
		return nil, fmt.Errorf("decode response: %w", err)
	}
	if result.TestNotificationToken == "" {
		return nil, errors.New("empty testNotificationToken in response")
	}
	return &result, nil
}

```