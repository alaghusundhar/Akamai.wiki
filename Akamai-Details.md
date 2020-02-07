

1. TCP_HIT: Object was fresh in cache and object from disk cache.
2. TCP_MISS: Object was not in cache, server fetched object from the forward server.
3. TCP_REFRESH_HIT: Object was stale in cache and was successfully refreshed with the origin on an If-Modified-Since request.
4. TCP_REFRESH_MISS: Object was stale in cache and refresh obtained a new object from forward server in response to our IF-Modified-Since request.
5. TCP_REFRESH_FAIL_HIT: Object was stale in cache and failed on refresh (couldn't reach origin) so the stale object was served .
6. TCP_IMS_HIT: IF-Modified-Since request from client and object was fresh in cache and served.
7. TCP_NEGATIVE_HIT: Object previously returned a "not found" (or any other negatively cacheable response) and that cached response was a hit for this new request.
8. TCP_MEM_HIT: Object was on disk and in the memory cache. Server served it without hitting the disk. 