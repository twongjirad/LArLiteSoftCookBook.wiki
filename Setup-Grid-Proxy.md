### the answer

    source /grid/fermiapp/products/common/etc/setups.sh
    setup jobsub_client
    kinit <username>
    kx509 Get authentication/proxy
    voms-proxy-init -noregen -rfc -voms fermilab:/fermilab/uboone/Role=Analysis

### annotated

(fill me in please)

### that's kind of a lot to type

     source ~/setup_grid_proxy.sh

### reference

http://microboone-docdb.fnal.gov:8080/cgi-bin/RetrieveFile?docid=4020&filename=IIT_20150106.pdf&version=2