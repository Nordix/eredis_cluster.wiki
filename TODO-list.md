Internal TODO list (Nordix)

## More detailed errors responses

`{error, no_connection}` => `{error, {no_connection, SubReason}}`

In most error cases, `{error, no_connection}` is returned. To be able to distinguish between different errors and take different actions in the application, more details are needed. We extend the `no_connection` atom to a 2-tuple. The added element SubReason can be a posix error code, `tcp_closed`, `reconnecting`, etc.

Status: TODO

## Make configurable for which errors the query should be retried

Some errors may indicate that the application should do something else rather than retry a query.

Add an option e.g. `{retry_errors, [...]}` or `{no_retry_errors, [...]}`.

Status: TODO

## Handle ASK redirects

ASK redirects are returned when the current key but not all keys in the same slot are moved to another Redis node. Currently, the same Redis node is retried over and over until we get a MOVED redirect instead. Then, the slot mapping is updated and the new Redis node is queried.

Status: TODO

## Use existing connection when refreshing slot mapping

Currently, eredis_cluster_monitor creates a new connection to one of the init nodes every time the slot mapping is updated. This is only needed to load the mappings the first time. Later, any existing connection can be used. Use a connection from one of the pools.

## Try next node if eredis:q/2 times out in eredis_cluster_monitor:get_cluster_info/5

Add a `catch exit:{timeout, _GenServerCall}` and handle it using a recursive call, as for other errors in this function.

Status: Under review; PR: https://github.com/Nordix/eredis_cluster/pull/29

Note: If eredis:q/2 times out here, it also means that the gen_server call in eredis_cluster_monitor:refresh_mapping/1 times out, which results in an exception in the caller process. Should we increase the timeout for this gen_server call?

## MOVED redirections and async refresh mapping

When we get a MOVED redirection, we actually get the new instance, so the query can be executed directly and we can start refreshing the slot mapping in the background. Currently, the query is not retried until the slot mapping has been updated.

Status: Idea

## Make use of the pipelining feature of eredis

Poolboy makes sure only one query is sent to Redis and a reply is received before the next query is sent. However, the eredis client has support for pipelining, so multiple calls could actually use the same eredis client instance. For example, eredis_cluster could have a smaller number of eredis clients per slot and just use round-robin when sending queries.

Status: Optimization idea, needs to be bench marked.

## Don't refresh mapping when poolboy:transaction/2 times out

There is no need to refresh slot mapping in this case.

Status: Done. Commit: https://github.com/Nordix/eredis_cluster/commit/d7f86927651970f01f5a404fb7561663ca7d9073