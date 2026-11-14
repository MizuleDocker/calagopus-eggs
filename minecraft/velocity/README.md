# Velocity (mimalloc)

The Pterodactyl Velocity egg on Skullians' performance images: Azul Zulu Java with the mimalloc allocator. **Allocator
flags** `-Dmimalloc=false` falls back to glibc malloc. Default image: Java 26 (`java_perf_26_zulu`); current
Velocity needs 21 or newer.

For native leak profiling, switch the server to the Jemalloc image; see the repository README.
