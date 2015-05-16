# Notizen
## Meta
* Graphiken zum Übernehmen:
    - Figure 4
    - Figure 5 ?
    - Figure 8 ?

## Inhalt
* Drop-in replacement for HTTP
* Server & client side implementation
* request mutliplexing
    - single tcp connection, multiple spdy request streams
    - enhanced http pipelining (pipelining currently not in use?, problems of pipelining?->"head of line blocking"?)
    - what is a stream? what is a frame?
    - more "full" packets
* request prioritization
    - used with rendering:
        * transfer of missing elements that block further rendering is priorized
        * transfers of displayed tab are priorized over transfers in hidden tabs
    - prioritization not only used in transfer, but also in time intensive generation of request answers on the server
* compression
    - Redudant Information send on every request (User Agent, Cookies)
    - "out-of-band compression dictionary based on a priori knowledge of common HTTP headers" ?
* server push
    - usable also to allow server to send soon to be needed information (sort of prefetch, but initiated by server who knows better what needs prefetching)
* reducing round trips: latency, mobile networks
* client side support (ie 11, chrome 4; firefox 11, 13 std akt. ; opera 12.10 ; Safari 8) mobile:(ie 11 ; Safari 8 ; silk; android webkit 3; chrome 42; firefox 37; opera mobile 12.1; ..?)
* server side support (mod_spdy, nodejs, nginx, ruby, python, jetty, go, erlang, ..?), (google(youtube, maps, search, mail, analytics, ..? - all ssl connections when clients support it), twitter, facebook, wikimedia, reddit, , ..?)
* tools (spdy indicator, spdy & quic intrinsics chrome)
* spdy gateways/proxies, CDN support, security problems?, problems with existing non-spdy proxies?
    - advantage to even regular SPDY:
        * usinge the same TCP connection for a client even for multiple servers in e.g. amazon datacenter
        * pooling tcp connections to popular servers, removing latency for establishing connection
        * both warm-up TCP connections before user sees latency
        * delegated DNS lookup
        * inteligent push (implemented e.g. Amazon Silk "predictive rendering"
        * caching proxy
        * transparent & extended variant of mobile acceleration proxies (e.g. opera turbo)
* IETF standard, major part of HTTP 2.0
* "secure by default" ?->how does spdy contribute?, NPN
* benchmarks SPDY vs HTTP 1.1? google: 15,4% faster page load, 51% reduced upload bytes, 4% reduction in download bytes, SPDY better than HTTP at higher package loss rates?!->why?
* Replacing TCP with QUIC
* Problems of TCP + Missuse of TCP (e.g. 24 parallel TCP connections for one HTTP connection)
    - HTTP standard is ignored, because it hasn't kept up, dirty workarounds used to increase performance
    - TCP traffic control is not designed to work that way
        * artificially high package losses, retransmit delays add to general latency
    - short lived TCP connections
    - server load of TCP session (essentially useless)
    - SPDY uses a single connection, multiplexes requests, TCP works again or QUIC is used 
    - repeated TCP warm-up avoided
