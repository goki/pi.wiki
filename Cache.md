The `syms` package, `cache.go` file has various functions for managing the caching of Symbols and Types generated during parsing.

The overall cache dir is in `os.UserCacheDir()/GoPi`, which is:
* `~/Library/Cache/GoPi/` -- MacOS (darwin)
* ? other platforms

Files are all saved directly in that one directory, with each file encoded with its path, using % instead of / for path separators.

It is up to the specific language to directly manage the cache saving / loading process -- see [[Go]] example `ParseDir` method that does this for Go.

