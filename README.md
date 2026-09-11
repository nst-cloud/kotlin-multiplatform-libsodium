> [!CAUTION]
> Experimental library!

# Libsodium bindings for Kotlin Multiplatform

Libsodium bindings project uses libsodium c sources and libsodium.js to provide a kotlin multiplatform wrapper library for libsodium. The library is feature complete and usable.

## Fork notice

This is a fork of [ionspin/kotlin-multiplatform-libsodium](https://github.com/ionspin/kotlin-multiplatform-libsodium) by [Ugljesa Jovanovic](https://github.com/ionspin), kept in sync with upstream and published under the `cloud.nst` group for [nst.cloud](https://github.com/nst-cloud).

## Installation

```kotlin
repositories {
    mavenCentral()
}

dependencies {
    implementation("cloud.nst:multiplatform-crypto-libsodium-bindings:0.9.7")
}
```
