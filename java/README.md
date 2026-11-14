# Generic Java (mimalloc)

The Pterodactyl generic Java egg on Skullians' performance images (Azul Zulu): runs any jar (the **Jar File** variable) with
the mimalloc allocator. **Allocator flags** `-Dmimalloc=false` falls back to glibc malloc. Default image: Java 26 (`java_perf_26_zulu`);
8 to 26 are available.

The upstream egg's "done" text is a placeholder (`change this text`): change it in the panel to a line your
application prints when it has started. For native leak profiling, switch the server to the Jemalloc image; see
the repository README.
