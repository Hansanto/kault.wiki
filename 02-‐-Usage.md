# Create client

The creation of the Vault client is based on Builder DSL.

The [VaultClient](https://github.com/Hansanto/kault/blob/main/src/commonMain/kotlin/io/github/hansanto/kault/VaultClient.kt) class contains a nested class `Default` that has the default values for the builder.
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
- Define it in the builder (useful for testing or if the token is predefined
- By generating a new one with an HTTP request (we will look at this later)

```kotlin
import io.github.hansanto.kault.VaultClient

val vaultClient = VaultClient {
    url = "http://localhost:8200"
    auth {
        token = "my-token"
    }
}
```

## With customized headers

> [!IMPORTANT]
> The header is built for each request, not just once the client has been built.

By default, only the headers [X-Vault-Token](https://developer.hashicorp.com/vault/docs/auth/token#authentication) and [X-Vault-Namespace](https://developer.hashicorp.com/vault/docs/enterprise/namespaces#vault-api-and-namespaces) are registered.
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

The parameter `client` is a lazy instance of the Vault client, so you can use it to retrieve a value from a service. For example:
```kotlin
val vaultClient = VaultClient {
    url = "http://localhost:8200"
    headers { client ->
        put("X-Vault-Token", client.auth.token)
    }
}
```

## With namespace

> [!NOTE]
> The use of namespace is a [plan entreprise](https://developer.hashicorp.com/vault/docs/enterprise/namespaces) of the Vault API.

You can select your namespace in the builder, it will be sent linked to the header [X-Vault-Namespace](https://developer.hashicorp.com/vault/docs/enterprise/namespaces#vault-api-and-namespaces).

```kotlin
import io.github.hansanto.kault.VaultClient

val vaultClient = VaultClient {
    url = "http://localhost:8200"
    namespace = "my-namespace"
}
```

# Authentication

You can generate a new authentication token with the [authentication services](https://github.com/Hansanto/kault/wiki#auth-methods) and the method `login`.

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

The instance `vaultClient.auth` provides a `login` method to call [authentication service](https://github.com/Hansanto/kault/wiki#auth-methods), read the response, and store the authentication token.

> [!IMPORTANT]
> The new token will override the previous token.

```kotlin
import io.github.hansanto.kault.auth.approle.login

vaultClient.auth.login {
  appRole.login { .. }
}
```

# Secret

Use `vaultClient.secret.kv2` to interact with the secret engine.

## Create or update

You have several ways to register a new secret.

The method `vaultClient.secret.kv2.createOrUpdateSecret` returns an instance of [KvV2WriteResponse](https://github.com/Hansanto/kault/blob/main/src/commonMain/kotlin/io/github/hansanto/kault/engine/kv/v2/response/KvV2WriteResponse.kt) that contains secret information.

```kotlin
val kv2 = vaultClient.secret.kv2
val response = kv2.createOrUpdateSecret(...)
print(response) // KvV2WriteResponse(createdTime=1970-01-01T00:00:00Z, customMetadata=null, deletionTime=null, destroyed=false, version=1)
```

### Object serialization

[Kotlin serialization](https://kotlinlang.org/docs/serialization.html) can be used to transform an instance of a class as a secret.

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

TODO