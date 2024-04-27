# Create client

The creation of the Vault client is based on Builder DSL.

The [VaultClient](https://github.com/Hansanto/kault/blob/main/src/commonMain/kotlin/io/github/hansanto/kault/VaultClient.kt)
class contains a nested class `Default` that has the default values for the builder.
You can use them to use the default values and add a new one.

## Basic configuration

Only the `url` parameter is mandatory in the builder.

```kotlin
import io.github.hansanto.kault.VaultClient

val vaultClient = VaultClient {
    url = "http://localhost:8200"
}
```

## With authentication token

To set the authentication token, you have two ways:

- Define it in the builder (useful for testing or if the token is predefined)
- By generating a new one with an HTTP request ([#Authentication](#Authentication))

```kotlin
import io.github.hansanto.kault.VaultClient

val vaultClient = VaultClient {
    url = "http://localhost:8200"
    auth {
        setTokenString("my-token")
        // or by setting the entire token information
        // tokenInfo {
        //    token = "my-token"
        //    accessor = "my-accessor"
        //    etc.
        // }
    }
}
```

### Auto-renew token

By default, the token is renewed automatically (if possible). You can change this behavior by setting the
parameter `autoRenewToken`.

```kotlin
import io.github.hansanto.kault.VaultClient
import kotlin.time.Duration.Companion.minutes

val vaultClient = VaultClient {
    url = "http://localhost:8200"
    auth {
        setTokenString("my-token")
        autoRenewToken = true
        // Renew the token 5 minutes before it expires
        renewBeforeExpiration = 5.minutes
    }
}

// Useful if only the token value is known without the other information (renewable, expirationDate)
// Will retrieve the token information and use it as the current token
vaultClient.auth.refreshTokenInfo()
```

## With customized headers

> [!IMPORTANT]
> The header is built for each request, not just once the client has been built.

By default, only the headers [X-Vault-Token](https://developer.hashicorp.com/vault/docs/auth/token#authentication)
and [X-Vault-Namespace](https://developer.hashicorp.com/vault/docs/enterprise/namespaces#vault-api-and-namespaces) are
registered.
You have the possibility the override them and create new ones.

```kotlin
import io.github.hansanto.kault.VaultClient

val vaultClient = VaultClient {
    url = "http://localhost:8200"
    headers { client ->
        VaultClient.Default.headers(this, client) // apply default headers
        put("My-Header", "My-Value")
    }
}
```

The parameter `client` is a lazy instance of the Vault client, so you can use it to retrieve a value from a service. For
example:

```kotlin
import io.github.hansanto.kault.VaultClient

val vaultClient = VaultClient {
    url = "http://localhost:8200"
    headers { client ->
        put("X-Vault-Token", client.auth.getTokenString())
    }
}
```

## With namespace

> [!NOTE]
> The use of namespace is a [plan entreprise](https://developer.hashicorp.com/vault/docs/enterprise/namespaces) of the
> Vault API.

You can select your namespace in the builder, it will be sent linked to the
header [X-Vault-Namespace](https://developer.hashicorp.com/vault/docs/enterprise/namespaces#vault-api-and-namespaces).

```kotlin
import io.github.hansanto.kault.VaultClient

val vaultClient = VaultClient {
    url = "http://localhost:8200"
    namespace = "my-namespace"
}
```

# Authentication

You can generate a new authentication token with
the [authentication services](https://github.com/Hansanto/kault/wiki#auth-methods) and the method `login`.

```kotlin
import io.github.hansanto.kault.auth.approle.login
import io.github.hansanto.kault.auth.kubernetes.login

// Get token from appRole auth method
val appRoleLoginResponse = vaultClient.auth.appRole.login { .. }

// Get token from kubernetes auth method
val kubernetesLoginResponse = vaultClient.auth.kubernetes.login { .. }

// Get token from username & password auth method
val userpassLoginResponse = vaultClient.auth.userpass.login("..", "..")

// etc.
```

## Store a new token

The instance `vaultClient.auth` provides a `login` method to
call [authentication service](https://github.com/Hansanto/kault/wiki#auth-methods), read the response, and store the
authentication token.

> [!IMPORTANT]
> The new token will override the previous token.

```kotlin
import io.github.hansanto.kault.auth.approle.login

vaultClient.auth.login {
    appRole.login { .. }
}

// New token will be used for the next requests automatically
```

## Auto-renew token

> [!IMPORTANT]
> The auto-renewal token system is enabled by default.
> It works only if some information is known about the token (renewable, expirationDate).

First of all, if your token doesn't contain the necessary information, you can retrieve it with the
method `refreshTokenInfo`.

```kotlin
vaultClient.auth.refreshTokenInfo()
```

The instance `vaultClient.auth` provides two methods, `enableAutoRenewToken` and `disableAutoRenewToken` to enable or
disable the auto-renewal token system.

```kotlin
vaultClient.auth.enableAutoRenewToken()
vaultClient.auth.disableAutoRenewToken()
```

Here are the rules followed by the auto-renewal token system (if enabled):

- If the token is not renewable, the system will not try to renew it.
- If the token is already expired, the system will not try to renew it.
- If a new token is defined, the system will try to renew it and not the previous one.

# Secret

Use `vaultClient.secret.kv2` to interact with the secret engine.

For example, we will take the following secret structure:

```json
{
  "key1": "value1",
  "key2": {
    "key3": "value3"
  }
}
```

## Create or update

You have several ways to register a new secret.

The method `vaultClient.secret.kv2.createOrUpdateSecret` returns an instance
of [KvV2WriteResponse](https://github.com/Hansanto/kault/blob/main/src/commonMain/kotlin/io/github/hansanto/kault/engine/kv/v2/response/KvV2WriteResponse.kt)
that contains secret information.

```kotlin
val kv2 = vaultClient.secret.kv2
val response = kv2.createOrUpdateSecret(...)
print(response) // KvV2WriteResponse(createdTime=1970-01-01T00:00:00Z, customMetadata=null, deletionTime=null, destroyed=false, version=1)
```

### Object serialization (recommended)

[Kotlin serialization](https://kotlinlang.org/docs/serialization.html) can be used to transform an instance of a class
into a secret.

```kotlin
import io.github.hansanto.kault.engine.kv.v2.createOrUpdateSecret

@Serializable
data class MySecret(val key1: String, val key2: MySubSecret) {

    @Serializable
    data class MySubSecret(val key3: String)
}

val kv2 = vaultClient.secret.kv2
kv2.createOrUpdateSecret("my-secret") {
    data(MySecret("value1", MySecret.MySubSecret("value3")))
}
```

You can also customize
the [Serializer](https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-core/kotlinx.serialization/-k-serializer/)
and
the [Json](https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-json/kotlinx.serialization.json/-json/)
to change the way your data is serialized.

```kotlin
import io.github.hansanto.kault.engine.kv.v2.createOrUpdateSecret

object MySecretSerializer : KSerializer<MySecret> {
    // ...
}

@Serializable
data class MySecret(val key1: String, val key2: MySubSecret) {

    @Serializable
    data class MySubSecret(val key3: String)
}

val kv2 = vaultClient.secret.kv2
kv2.createOrUpdateSecret("my-secret") {
    data(
        data = MySecret("value1", MySecret.MySubSecret("value3")),
        serializer = MySecretSerializer, // optional
        format = Json { // optional
            serializersModule = SerializersModule {
                // ...
            }
        }
    )
}
```

### Json Object

You can use directly
the [JsonElement](https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-json/kotlinx.serialization.json/-json-element/)
classes to build your data.

```kotlin
import io.github.hansanto.kault.engine.kv.v2.createOrUpdateSecret

val kv2 = vaultClient.secret.kv2
kv2.createOrUpdateSecret("my-secret") {
    data = JsonObject(
        mapOf(
            "key1" to JsonPrimitive("value1"),
            "key2" to JsonObject(
                mapOf("key3" to JsonPrimitive("value3"))
            )
        )
    )
}
```

## Read secret

The method `vaultClient.secret.kv2.readSecret` returns an instance
of [KvV2ReadResponse](https://github.com/Hansanto/kault/blob/main/src/commonMain/kotlin/io/github/hansanto/kault/engine/kv/v2/response/KvV2ReadResponse.kt)
that contains secret information.

By default, the method will return the most recent version of the secret.

```kotlin
val kv2 = vaultClient.secret.kv2
val response = kv2.readSecret("my-secret")
print(response) // KvV2ReadResponse(data={"key1":"value1","key2":{"key3":"value3"}}, metadata=Metadata(createdTime=1970-01-01T00:00:00Z, customMetadata=null, deletionTime=null, destroyed=false, version=1))
```

### Read a specific version

You can specify the version of the secret you want to read.

```kotlin
val kv2 = vaultClient.secret.kv2
// Read the version 8 of the secret
val response = kv2.readSecret("my-secret", 8)
print(response) // KvV2ReadResponse(data={"key1":"value1","key2":{"key3":"value3"}}, metadata=Metadata(createdTime=1970-01-01T00:00:00Z, customMetadata=null, deletionTime=null, destroyed=false, version=8))
```

### Object deserialization (recommended)

[Kotlin serialization](https://kotlinlang.org/docs/serialization.html) can be used to transform a secret into an
instance of a class.

If more fields are present in the secret than in the class, they will be ignored.

```kotlin
@Serializable
data class MySecret(val key1: String, val key2: MySubSecret) {

    @Serializable
    data class MySubSecret(val key3: String)
}

val kv2 = vaultClient.secret.kv2
val response = kv2.readSecret("my-secret")
val mySecret = response.data<MySecret>()
print(mySecret) // MySecret(key1=value1, key2=MySubSecret(key3=value3))
```

You can also customize
the [Serializer](https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-core/kotlinx.serialization/-k-serializer/)
and
the [Json](https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-json/kotlinx.serialization.json/-json/)
to change the way your secret is deserialized.

```kotlin
object MySecretSerializer : KSerializer<MySecret> {
    // ...
}

@Serializable
data class MySecret(val key1: String, val key2: MySubSecret) {

    @Serializable
    data class MySubSecret(val key3: String)
}

val kv2 = vaultClient.secret.kv2
val response = kv2.readSecret("my-secret")
val mySecret = response.data<MySecret>(
    serializer = MySecretSerializer, // optional
    format = Json { // optional
        serializersModule = SerializersModule {
            // ...
        }
    }
)
print(mySecret) // MySecret(key1=value1, key2=MySubSecret(key3=value3))
```

### Json Object

The field `data` of the response is
a [JsonObject](https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-json/kotlinx.serialization.json/-json-object/)
class.

You can get a specific key or the entire object.

```kotlin
val kv2 = vaultClient.secret.kv2
val response = kv2.readSecret("my-secret")
val data = response.data
println(data) // {"key1":"value1","key2":{"key3":"value3"}}
println(data?.get("key1")) // "value1"
println(data?.get("key2")) // {"key3":"value3"}
```
