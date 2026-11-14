# Paper (native leak profiling)

The Pterodactyl Paper egg on Skullians' native-leak-profiling images: Jemalloc by default, with optional
Jemalloc/Jeprof heap dumps (`-Ddump=true`) and thread-dump analysis (`-Danalyse=true -Dinterval=60
-Dkeyword=<word>`) through the **Native leak profiling flags** variable. Default image: Java 25. Older Minecraft
versions need an older Java: 1.20.5+ needs 21, 1.18-1.20.4 needs 17, 1.17 needs 16 (not
published by these images), and older versions 11 or 8.

Output lands in the server's `dumps/` directory. See the repository README for details and other image variants.
