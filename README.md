# calagopus-eggs

Calagopus eggs (native YAML format) for Minecraft and Java servers, running on the **performance images** from
Skullians' [native-leak-profiling](https://github.com/Skullians/native-leak-profiling): Azul Zulu Java with
Microsoft's [mimalloc](https://github.com/microsoft/mimalloc) allocator instead of glibc malloc.

| Egg | File | Based on |
|---|---|---|
| Paper | `minecraft/paper/egg-paper-mimalloc.yml` | [pterodactyl/game-eggs](https://github.com/pterodactyl/game-eggs) `minecraft/java/paper` |
| Velocity | `minecraft/velocity/egg-velocity-mimalloc.yml` | [pterodactyl/game-eggs](https://github.com/pterodactyl/game-eggs) `minecraft/proxy/java/velocity` |
| Generic Java | `java/egg-java-mimalloc.yml` | [pterodactyl/generic-eggs](https://github.com/pterodactyl/generic-eggs) `java` |

The install scripts, config file edits and variables are the upstream eggs', converted to Calagopus' own egg
format. The changes:

- **Images:** `ghcr.io/skullians/native-leak-profiling:java_perf_<version>_zulu` (Azul Zulu + mimalloc)
  instead of the Pterodactyl yolks. The default in every egg is `java_perf_26_zulu`.
- **Allocator flags:** an `ALLOCATOR_FLAGS` variable, placed right after `java` in the startup command. Empty
  by default (mimalloc on); `-Dmimalloc=false` falls back to glibc malloc without changing the image.

The image repository marks the mimalloc images as **experimental**: mimalloc is faster than Jemalloc, but has
none of its profiling. Watch memory use after switching a server to them.

## Tracking down a native memory leak

The performance images can't profile. When a server's off-heap memory keeps growing, move that one server to
the Jemalloc image for the same Java version, which has the profiling tools:

1. Server → **Startup** → Docker image: `ghcr.io/skullians/native-leak-profiling:java_<version>` (custom image,
   admins only), e.g. `java_26_zulu` instead of `java_perf_26_zulu`.
2. **Allocator flags:** `-Ddump=true` for Jemalloc/Jeprof heap profiles (GIFs in `dumps/output`, ~200-300 KiB
   each, every 2 GiB allocated), and/or `-Danalyse=true -Dinterval=60 -Dkeyword=<word>` for thread dumps
   containing `<word>` in `dumps/traces`.
3. Restart. Switch back to the `java_perf_<version>_zulu` image and clear the flags when done.

How to read the GIFs: [jeffgriffith/native-jvm-leaks](https://github.com/jeffgriffith/native-jvm-leaks/blob/master/README.md).
In short, allocations reaching `je_malloc_default` without passing through `os::malloc` are the likely leak.

## Other image variants

Each egg lists the Zulu mimalloc image per Java version. The image repository also publishes `java_perf_<v>`
(Adoptium) and `java_perf_<v>` with `_noble`, `_graalvm` and `_corretto` suffixes, Jemalloc images (`java_<v>[_variant]`) and TCMalloc
images (`java_tcmalloc_<v>[_zulu]`); see its README for which versions exist. Add one to the egg's **Docker
Images** in the panel (or to `docker_images` in the YAML), or set it per server.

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
