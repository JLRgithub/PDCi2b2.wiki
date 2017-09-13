# Running PDCi2b2 
PDCi2b2 is a client-server application to be deployed on two different cloud providers. The first cloud provider (also storage cloud provider - SCP) is responsible for storing encrypted aggregate-level i2b2 data. The second cloud provider (also proxy cloud provider - PCP) is responsible for helping SCP during the re-encryption phase.

# Cloud Setup
1. Depending on the architecture and OS of the servers being used (default is amd64) execute:

`./compileLinux.sh` or `./compileMac.sh` or `./compileWindows.sh`
 
2. Copy the executable to each cloud server (both SCP and PCP)

`scp $GOPATH/src/github.com/JLRgithub/PDCi2b2/app/PDCi2b2 .`

3. For each server run a "server setup" and follow the installation guide

`./PDCi2b2 server setup`

4. Create in your client machine (the one that will act as your client) a group.toml and append the content of all the public.toml files created during each setup.

# Extraction Transformation and Loading (ETL) Phase  

1. Depending on the architecture and OS of the servers being used (default is amd64) execute:

`./compileLinux.sh` or `./compileMac.sh` or `./compileWindows.sh`

2. Copy the executable and example data files to each server

`scp $GOPATH/github.com/lca1/unlynx/app/default/unlynx .`

`scp $GOPATH/github.com/lca1/unlynx/app/default/unlynx_test_data.txt .`

NOTE. To generate random data just have a look at:

 github.com/lca1/unlynx/services/data/handle_data_test.go

3. For each server run a "server setup" and follow the installation guide

`./unlynx server setup`

4. Create in your client machine (the one that will act as your client) a group.toml and append the content of all the public.toml files created during each setup.

5. Start each UnLynx conode

`./unlynx server -c private.toml`

6. Run a query, for example:

`./unlynx -d 1 -f group.toml -s "{s0, s1}" -w "{w0, 1, w1, 1}" -p "(v0 == v1 && v2 == v3)" -g "{g0, g1, g2}"`

What each flag stands for:

-d = debug level;
-f = group definition file;
-s = select attributes;
-w = where attributes + values;
-p = query predicate;
-g = group by attributes

