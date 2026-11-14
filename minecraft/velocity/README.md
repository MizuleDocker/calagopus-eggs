# Velocity (mimalloc)

The Pterodactyl Velocity egg on Skullians' performance images: Java with the mimalloc allocator. **Allocator
flags** `-Dmimalloc=false` falls back to glibc malloc. Default image: Java 21 (current Velocity needs 21 or
newer).

For native leak profiling, switch the server to the Jemalloc image; see the repository README.
