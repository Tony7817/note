# 配置
## Stripe
需要配置非沙盒环境的
1. STRIPE_API_KEY=
2. STRIPE_WEBHOOK_SECRET=
![](https://p.ipic.vip/q3swqm.png)

## Apple
### 配置notification endpoint
![](https://p.ipic.vip/114cin.png)
doc
[https://developer.apple.com/help/app-store-connect/configure-in-app-purchase-settings/enter-server-urls-for-app-store-server-notifications](https://developer.apple.com/help/app-store-connect/configure-in-app-purchase-settings/enter-server-urls-for-app-store-server-notifications)

### server配置项
issuer_id： 用来组成jwt token cliaims的iss字段

key_id：用来配置jwt的header的kid字段
```go
func (s *BillingService) generateAppStoreAuthToken() (string, error) {
	key, err := s.parseAppStorePrivateKey()
	if err != nil {
		return "", err
	}

	now := time.Now().UTC()
	claims := jwt.MapClaims{
		"iss": s.appStoreConfig.IssuerID,
		"iat": now.Unix(),
		"exp": now.Add(5 * time.Minute).Unix(),
		"aud": "appstoreconnect-v1",
		"bid": s.appStoreConfig.BundleID,
	}

	token := jwt.NewWithClaims(jwt.SigningMethodES256, claims)
	token.Header["kid"] = s.appStoreConfig.KeyID
	token.Header["typ"] = "JWT"

	signed, err := token.SignedString(key)
	if err != nil {
		return "", errors.From(errors.ErrInternal, fmt.Errorf("failed to sign app store token: %w", err))
	}
	return signed, nil
}
```

### 发送test notification
see billing_code.md
### 环境变量
1. 需要配置APP_STORE_ISSUER_ID、Environment、KeyID、BundleID、PrivateKey
文档：
https://developer.apple.com/help/app-store-connect/configure-in-app-purchase-settings/enter-server-urls-for-app-store-server-notifications
https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api
APP_STORE_ISSUER_ID=6f6e9b3e-a6a2-4245-a730-3fd16e96ca62
APP_STORE_ENVIRONMENT=product
APP_STORE_KEY_ID=NDF56B5V2F
APP_STORE_BUNDLE_ID=ai.domusnext.nori
APP_STORE_PRIVATE_KEY=加密私钥
正式环境和测试环境用一套即可，只负责编解码
![](https://p.ipic.vip/rwhklt.png)

## Google
相关文档：

[https://developer.android.com/google/play/billing/getting-ready?hl=zh-cn#configure-rtdn](https://developer.android.com/google/play/billing/getting-ready?hl=zh-cn#configure-rtdn)

### 概念
#### oauth
##### 解决问题场景
在 Web 或 App 中，经常出现这样的场景：

+ 我的服务 **Server A** 想访问某个用户在 **Server B（第三方）** 上的资源（如 Google Drive、GitHub、Facebook）。
+ 但用户 **不能直接把账号密码给 Server A**（风险巨大，也违反安全规范）。

**OAuth 就是一个“授权访问协议”**，让用户可以“授权某个客户端使用其资源”，而不暴露自己的密码。

一句话描述 OAuth 的目标：

**让用户在不把密码交给第三方应用的前提下，控制第三方应用对自己资源的访问权限（范围 + 时长）**。

##### oauth
| 角色 | 描述 |
| --- | --- |
| **Resource Owner（资源所有者）** | 用户。真正拥有资源的人。 |
| **Client（客户端）** | 想要访问资源的第三方应用，比如你的服务。 |
| **Authorization Server（授权服务器）** | 用于登陆、授权、发 token 的服务器。例如 Google OAuth Server。 |
| **Resource Server（资源服务器）** | 真正存放用户资源的地方，例如 Google Drive API。 |


##### 访问流程
OAuth 的核心流程可以拆解为：  
**授权 → 获取令牌 → 用令牌访问资源**

下面是最标准的 Authorization Code Flow（最常用的安全流程，也是你在生产环境中必须使用的流程）。

#### service account
what is it?

[https://cloud.google.com/docs/authentication/tokens?hl=zh-cn](https://cloud.google.com/docs/authentication/tokens?hl=zh-cn)

Google的支付通知必须使用google cloud的pub/sub

#### google API enable：
[https://console.developers.google.com/apis/api/androidpublisher.googleapis.com/overview?project=317316123](https://console.developers.google.com/apis/api/androidpublisher.googleapis.com/overview?project=317316123)

### 配置项
#### 项目
创建一个google cloud的项目区分生产和测试
![](https://p.ipic.vip/xbu9cx.png)
#### 主题
选择项目后，创建一个主题，用来接受支付消息

#### 订阅
给主题创建一个订阅

#### service account
service account用来请求google的api接口，比如获取订阅信息

也用来在server获取pub sub的消息，区分dei和prod的service account

一、创建

配置方法，使用gcloud cli

```plain
# 登陆
gcloud auth application-default login

# 创建iam用户，并赋予权限
gcloud projects add-iam-policy-binding nori-ee959 --member="serviceAccount:proserver@nori-ee959.iam.gserviceaccount.com" --role=roles/pubsub.subscriber

# 下载key.json
gcloud iam service-accounts keys create key.json \
  --iam-account=devserver@nori-ee959.iam.gserviceaccount.com
```  

创建好后给service account配置权限

![](https://cdn.nlark.com/yuque/0/2025/png/38658354/1764050001426-2b24fc46-d3a9-4bf1-90b5-731fde9238e6.png)


这个权限是通过这个service account请求google cloud的时候，可以推送和拉取消息

二、配置 google play console权限

配置到google play console权限后，通过这个service account可以请求google api获取订阅详情

将这个service account的邮箱添加到Google play console

![](https://cdn.nlark.com/yuque/0/2025/png/38658354/1764050138716-7b75cf29-9bc6-4e64-a445-f250e8fb1eab.png)


![](https://cdn.nlark.com/yuque/0/2025/png/38658354/1764050191663-69afd436-51a1-4b34-b023-dbdbfc598bc9.png)


3. 将Google play 推送订阅的权限配置到google cloud的 pub/sub中

![](https://cdn.nlark.com/yuque/0/2025/png/38658354/1764050273628-63b45007-3e4b-4003-ac19-a0fd80a59c49.png)

在google cloud的pub/sub的主题这里，选中这个主题，添加主账号，将service account的邮件添加进去，赋予 publisher权限
#### 环境变量
配置环境变量：
GOOGLE_PLAY_PUBSUB_ENABLED=true
GOOGLE_PLAY_PUBSUB_PROJECT_ID=nori-ee959
GOOGLE_PLAY_PUBSUB_SUBSCRIPTION_ID=[创建的订阅id]
GOOGLE_PLAY_PUBSUB_CREDENTIALS_JSON=[key.json]的内容

# 代码关键部分梳理
## google api鉴权流程
```plantuml
@startuml
:load service account json;
:create google creadentials;
:create oauth http client with transport;
@enduml
```

```go
	s.googlePlayClientOnce.Do(func() {
		initCtx := ctx
		if initCtx == nil {
			initCtx = context.Background()
		}

		cfg := s.googlePlayConfig()
		credJSON := strings.TrimSpace(cfg.PubSub.CredentialsJSON)

		if credJSON != "" {
			creds, err := google.CredentialsFromJSON(initCtx, []byte(credJSON), scope)
			if err != nil {
				s.googlePlayClientErr = err
				return
			}
			s.googlePlayClient = oauth2.NewClient(initCtx, creds.TokenSource)
			return
		}

		client, err := google.DefaultClient(initCtx, scope)
		if err != nil {
			s.googlePlayClientErr = err
			return
		}
		s.googlePlayClient = client
	})
```

**使用once只生成一次http client，如果google的oauth token过期了，是否会请求Google api失败？**

不会。oauth实现的http.RoundTripper接口的RoundTrip方法中，会向https://www.googleapis.com/auth/androidpublisher自动请求并刷新Token

源代码入口:
- http.Client.Do()
- oauth/transport.go

代码调用流程
```plantuml
@startuml
:http.Client.Do(req);
:client.send();
:RountTripper.RoundTripe();
:oauth.Transport.Source.Token();
if (token is not null && token is not expired in 10s?) then(yes)
	:use token;
else
	:request google api to obtain new token;
endif
:request google api with token;
@enduml
```

## google api 请求

endpoint:
```go
	if baseURL == "" {
		baseURL = "https://androidpublisher.googleapis.com"
	}
	// doc: https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get?hl=zh-cn
	endpoint := fmt.Sprintf(
		"%s/androidpublisher/v3/applications/%s/purchases/subscriptionsv2/tokens/%s",
		baseURL,
		url.PathEscape(packageName),
		url.PathEscape(purchaseToken),
	)
```

