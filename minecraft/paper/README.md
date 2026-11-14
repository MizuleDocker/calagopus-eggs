# Paper (mimalloc)

The Pterodactyl Paper egg on Skullians' performance images: Java with the mimalloc allocator. **Allocator
flags** `-Dmimalloc=false` falls back to glibc malloc. Default image: Java 25. Older Minecraft versions need an
older Java: 1.20.5+ needs 21, 1.18-1.20.4 needs 17, 1.17 needs 16 (not published by these images), and older
versions 11 or 8.

For native leak profiling, switch the server to the Jemalloc image; see the repository README.
