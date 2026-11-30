# calagopus-eggs

Calagopus eggs (native YAML format) for Minecraft and Java servers, running on the **performance images** from
Skullians' [native-leak-profiling](https://github.com/Skullians/native-leak-profiling): Azul Zulu Java with
Microsoft's [mimalloc](https://github.com/microsoft/mimalloc) allocator instead of glibc malloc.

| Egg | File | Based on |
|---|---|---|
| Paper | `minecraft/paper/egg-paper-mimalloc.yml` | [pterodactyl/game-eggs](https://github.com/pterodactyl/game-eggs) `minecraft/java/paper` |
| Velocity | `minecraft/velocity/egg-velocity-mimalloc.yml` | [pterodactyl/game-eggs](https://github.com/pterodactyl/game-eggs) `minecraft/proxy/java/velocity` |
| Generic Java | `java/egg-java-mimalloc.yml` | [pterodactyl/generic-eggs](https://github.com/pterodactyl/generic-eggs) `java` |
| Node.js | `nodejs/egg-nodejs.yml` | [pterodactyl/generic-eggs](https://github.com/pterodactyl/generic-eggs) `nodejs` |
| Next.js | `nodejs/egg-nextjs.yml` | [pterodactyl/generic-eggs](https://github.com/pterodactyl/generic-eggs) `nodejs`, see [nodejs/README-nextjs.md](nodejs/README-nextjs.md) |
| pnpm | `nodejs/egg-pnpm.yml` | [pterodactyl/generic-eggs](https://github.com/pterodactyl/generic-eggs) `nodejs`, see [nodejs/README-pnpm.md](nodejs/README-pnpm.md) |

The Node.js egg uses Calagopus' own Node.js images (LTS releases only) instead; see
[nodejs/README.md](nodejs/README.md). Everything below is about the three Java eggs.

The install scripts, config file edits and variables are the upstream eggs', converted to Calagopus' own egg
format. The changes:

- **Images:** `ghcr.io/skullians/native-leak-profiling:java_perf_<version>_zulu` (Azul Zulu + mimalloc)
  instead of the Pterodactyl yolks. The default in every egg is `java_perf_26_zulu`.
- **Allocator flags:** an `ALLOCATOR_FLAGS` variable, placed right after `java` in the startup command. Empty
  by default (mimalloc on); `-Dmimalloc=false` falls back to glibc malloc without changing the image.

The image repository marks the mimalloc images as **experimental**: mimalloc is faster than Jemalloc, but has
none of its profiling. Watch memory use after switching a server to them.

## Startup commands and memory

Each egg has more than one startup command; pick one per server under **Startup**:

| Egg | Commands |
|---|---|
| Paper | Aikar's flags (G1, under 12 GB), the default; Aikar's flags (G1, 12 GB and up); Generational ZGC (Java 21+) |
| Velocity | Velocity's recommended G1 flags, the default; Generational ZGC (Java 21+) |
| Generic Java | G1, the default; Generational ZGC (Java 21+) |

What all of them share:

- **Heap as a share of the memory limit**, through the **Heap size (% of memory)** variable (`HEAP_PERCENT`): 80%
  for Paper and Generic Java, 70% for Velocity. It sets both the initial and the maximum heap
  (`InitialRAMPercentage`/`MaxRAMPercentage`), so `-XX:+AlwaysPreTouch` commits the whole heap at start. The rest
  of the limit stays free for off-heap memory: metaspace, threads, the JIT code cache and direct buffers. The
  upstream eggs gave the heap 95-100% of the limit, which gets a JVM with real off-heap use killed by the
  container's out-of-memory killer; a proxy, with Netty's direct buffers, more than most. Admins can change the
  percentage per server; raise it only for a server that never gets near its limit.
- **`-XX:+IgnoreUnrecognizedVMOptions`**, because one command runs on every Java version from 8 to 26: a flag one
  JVM doesn't know is skipped instead of stopping the server. The flip side: a mistyped flag is skipped silently
  too, so check `ps`/the console line after changing a command.
- **`-XX:+ExitOnOutOfMemoryError`**: a JVM out of heap exits (and the panel restarts it) instead of limping on
  half-broken.
- `-XX:+DisableExplicitGC` only in Aikar's (Paper) set. Velocity and Generic Java leave `System.gc()` alone, since
  the JDK uses it to free direct buffers.

Tested on the `java_perf_<v>_zulu` images for Java 8, 17, 21 and 26 under a 1 GiB limit: every command starts, picks
the intended collector, and sizes the heap to ~820 MiB. Java 26 prints a harmless deprecation warning for
`-XX:+ParallelRefProcEnabled`.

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
