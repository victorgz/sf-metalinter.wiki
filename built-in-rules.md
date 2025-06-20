# 📋 Built-in Rules

SF Metalinter comes with a comprehensive set of built-in rules to help maintain high-quality Salesforce metadata.

## 📊 Rule Priority Levels

| Priority | Level | Icon | Description | Exit Code |
|----------|-------|------|-------------|-----------|
| 1 | Error | 🔴 | Must fix - blocks deployment | 1 |
| 2 | Warning | 🟡 | Should fix - allows deployment | 0* |
| 3 | Info | ℹ️ | Nice to fix - suggestions only | 0 |

*Use `--strict` flag to treat warnings as errors

---

## 📋 Available Rules

- [`deprecated-api-version`](#deprecated-api-version)
- [`flow-inactive`](#flow-inactive)
- [`missing-description`](#missing-description)
- [`named-credential-no-hardcoded-password`](#named-credential-no-hardcoded-password)
- [`object-external-sharing-no-readwrite`](#object-external-sharing-no-readwrite)
- [`object-internal-sharing-no-readwrite`](#object-internal-sharing-no-readwrite)

### `deprecated-api-version`

API Version is deprecated (< 30.0)

**Default Priority:** 2  
**Applies to:** All XML metadata files  
**Why:** Using deprecated API versions can lead to compatibility issues and missing features.

```xml
<!-- ❌ Bad -->
<ApexClass>
    <apiVersion>25.0</apiVersion>
</ApexClass>

<!-- ✅ Good -->
<ApexClass>
    <apiVersion>58.0</apiVersion>
</ApexClass>
```

---

### `flow-inactive`

Flow should be active

**Default Priority:** 3  
**Applies to:** Flow metadata files (`**/*.flow-meta.xml`)  
**Why:** Inactive flows won't execute and may indicate unfinished work.

```xml
<!-- ❌ Suggestion -->
<Flow>
    <status>Draft</status>
</Flow>

<!-- ✅ Good -->
<Flow>
    <status>Active</status>
</Flow>
```

---

### `missing-description`

XML metadata is missing description

**Default Priority:** 2  
**Applies to:** All XML metadata files  
**Why:** Descriptions help developers understand the purpose and functionality of metadata components.

---

### `named-credential-no-hardcoded-password`

Named Credential should not have a password explicitly set

**Default Priority:** 1  
**Applies to:** Named Credential metadata files (`**/*.namedCredential-meta.xml`)  
**Why:** Hardcoded passwords in metadata are a security risk. Use OAuth or other secure authentication methods.

```xml
<!-- ❌ Bad -->
<NamedCredential>
    <protocol>Password</protocol>
    <password>mypassword</password>
</NamedCredential>

<!-- ✅ Good -->
<NamedCredential>
    <protocol>OAuth</protocol>
    <oauthConfig>...</oauthConfig>
</NamedCredential>
```

---

### `object-external-sharing-no-readwrite`

Object external sharing should not be set to Public ReadWrite

**Default Priority:** 1  
**Applies to:** Custom Object metadata files (`**/*.object-meta.xml`)  
**Why:** Public Read/Write external sharing can expose sensitive data to external users.

```xml
<!-- ❌ Bad -->
<CustomObject>
    <externalSharingModel>ReadWrite</externalSharingModel>
</CustomObject>

<!-- ✅ Good -->
<CustomObject>
    <externalSharingModel>Private</externalSharingModel>
</CustomObject>
```

---

### `object-internal-sharing-no-readwrite`

Object internal sharing should not be set to Public Read/Write

**Default Priority:** 3  
**Applies to:** Custom Object metadata files (`**/*.object-meta.xml`)  
**Why:** Public Read/Write sharing can lead to data security concerns. Consider more restrictive sharing models.

```xml
<!-- ❌ Suggestion -->
<CustomObject>
    <sharingModel>ReadWrite</sharingModel>
</CustomObject>

<!-- ✅ Good -->
<CustomObject>
    <sharingModel>Private</sharingModel>
</CustomObject>
```

---
