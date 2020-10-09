### Issue
* When parsing MRT records from http://archive.routeviews.org/,
  current dpkt.bgp module cannot parse some records.
* Errors produced by dpkt.bgp module is related to `ExtendedRouteIPV4`.

### RFC7911, Advertisement of Multiple Paths in BGP, Standards Track, July 2016

* RFC7911, "6. Deployment Considerations" says:
 > However, if, for example, **a packet analyzer** is used on the wire to examine an active BGP session,
   **it may not be able to properly decode the BGP UPDATES** because it lacks prior knowledge of the exchanged Capabilities.
* RFC7911, "3. Extended NLRI Encodings" defined "Extended NLRI" (in dpkt.bgp, it is called `ExtendedRouteIPV4`).
* But, on the wire of BGP message, we cannot detect and parse these elements 
  when we don't know which BGP peer opened BGP session with ADD-PATH Capability or not.
* So, to parse this new feature, we need guessing if NLRI portion of BGP Update message is Extended NLRI format or RFC4271 normal NLRI format.
* I found WireShark can do this and check its source code, added simple function `is_addpath_prefix4()` in dpkt.bgp module to detect 'Extended NLRI' format effectively.
* Function `is_addpath_prefix4()` does guessing only. So, it could fail to determine whether the NLRI portion of BGP Update message is 'Extended NLRI' or not.
* Function `is_addpath_prefix4()` is also applied to parsing Withdrawn section of BGP Update message. (according to RFC7911)