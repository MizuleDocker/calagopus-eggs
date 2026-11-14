# Velocity (native leak profiling)

The Pterodactyl Velocity egg on Skullians' native-leak-profiling images: Jemalloc by default, with optional
Jemalloc/Jeprof heap dumps (`-Ddump=true`) and thread-dump analysis (`-Danalyse=true -Dinterval=60
-Dkeyword=<word>`) through the **Native leak profiling flags** variable. Default image: Java 21 (current
Velocity needs 21 or newer).

These images exist because of a native leak in a Velocity proxy (ZIP inflators a plugin never closed), so a
proxy is a good place to use them. Output lands in the server's `dumps/` directory. See the repository README
for details and other image variants.
