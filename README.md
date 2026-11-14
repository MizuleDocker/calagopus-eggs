# calagopus-eggs

Calagopus eggs (native YAML format) for Minecraft and Java servers, running on Skullians'
[native-leak-profiling](https://github.com/Skullians/native-leak-profiling) images: Java with the Jemalloc
allocator, plus optional Jemalloc/Jeprof heap dumps and thread-dump analysis for tracking down native
(off-heap) memory leaks.

| Egg | File | Based on |
|---|---|---|
| Paper | `minecraft/paper/egg-paper-native-leak-profiling.yml` | [pterodactyl/game-eggs](https://github.com/pterodactyl/game-eggs) `minecraft/java/paper` |
| Velocity | `minecraft/velocity/egg-velocity-native-leak-profiling.yml` | [pterodactyl/game-eggs](https://github.com/pterodactyl/game-eggs) `minecraft/proxy/java/velocity` |
| Generic Java | `java/egg-java-native-leak-profiling.yml` | [pterodactyl/generic-eggs](https://github.com/pterodactyl/generic-eggs) `java` |

The install scripts, config file edits and variables are the upstream eggs', converted to Calagopus' own egg
format. The changes:

- **Images:** `ghcr.io/skullians/native-leak-profiling:java_<version>` (Eclipse Adoptium + Jemalloc) instead of
  the Pterodactyl yolks. The first image in each egg is its default.
- **Profiling flags:** a `PROFILING_FLAGS` variable, placed right after `java` in the startup command. Empty by
  default, which means Jemalloc is on and all profiling is off.

## Profiling

Set **Native leak profiling flags** on a server (Startup tab), then restart it:

| Flags | Effect |
|---|---|
| *(empty)* | Jemalloc as the allocator, no profiling |
| `-Ddump=true` | Jemalloc heap profiles every 2 GiB allocated, converted to Jeprof GIFs in `dumps/output` (each ~200-300 KiB; they pile up on long runs) |
| `-Danalyse=true -Dinterval=60 -Dkeyword=<word>` | a thread dump every `interval` seconds; dumps containing `<word>` are kept in `dumps/traces` |
| `-Djemalloc=false` | back to glibc malloc |

How to read the GIFs: [jeffgriffith/native-jvm-leaks](https://github.com/jeffgriffith/native-jvm-leaks/blob/master/README.md).
In short, allocations reaching `je_malloc_default` without passing through `os::malloc` are the likely leak.

## Other image variants

Each egg lists the default Jemalloc (Adoptium) image per Java version. The image repository also publishes, per
Java version (see its README for which versions exist):

| Variant | Tag | Notes |
|---|---|---|
| Adoptium on Ubuntu Noble | `java_<v>_noble` | |
| GraalVM | `java_<v>_graalvm` | |
| Azul Zulu | `java_<v>_zulu` | |
| Amazon Corretto | `java_<v>_corretto` | |
| Mimalloc (performance, no profiling) | `java_perf_<v>[_variant]` | experimental; disable with `-Dmimalloc=false` |
| TCMalloc | `java_tcmalloc_<v>[_zulu]` | experimental; disable with `-Dtcmalloc=false` |

To offer one, add it to the egg's **Docker Images** in the panel (or to `docker_images` in the YAML), or set it
per server.

## Adding this repository to Calagopus

The repository is private, so the panel needs a read-only token:

1. GitHub → Settings → Developer settings → Fine-grained tokens → generate one for this repository only, with
   **Contents: Read-only** and nothing else.
2. Calagopus admin → **Egg Repositories** → **Create**: Git Repository
   `https://github.com/powercasgamer/calagopus-eggs.git`, then **Repository Credentials** → **Password**:
   username `powercasgamer`, password the token.
3. **Sync**, then install the eggs from the repository's **Eggs** tab into a nest.

Store the token in Bitwarden with the server's other credentials, and renew it before it expires.

## License

MIT, see [LICENSE](LICENSE). The eggs are derived from the MIT-licensed Pterodactyl egg repositories; their
copyright notices are kept there.
