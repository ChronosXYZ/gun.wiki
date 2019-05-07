*put.js*  
`function map(v,k,n, at)`: the gist is... you traverse into each branch and only read the soul, if at any point on any branch data is not found, then all data beneath that can just be generated also (no need to read), this is done in parallel. You don't need to read the full node on any of them, just soul. I also had to do an annoying thing which is check if during async op that some other code already generated a soul for it then resolve to that as a fallback. 

