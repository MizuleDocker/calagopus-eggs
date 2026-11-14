# Generic Java (native leak profiling)

The Pterodactyl generic Java egg on Skullians' native-leak-profiling images: runs any jar (the **Jar File**
variable) with Jemalloc by default, with optional Jemalloc/Jeprof heap dumps (`-Ddump=true`) and thread-dump
analysis (`-Danalyse=true -Dinterval=60 -Dkeyword=<word>`) through the **Native leak profiling flags** variable.
Default image: Java 25; 8 to 27 are available.

The upstream egg's "done" text is a placeholder (`change this text`): change it in the panel to a line your
application prints when it has started. Output lands in the server's `dumps/` directory. See the repository
README for details and other image variants.
