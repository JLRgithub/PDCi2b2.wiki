Each application defines a set of APIs and deployment steps to install UnLynx in multiple conodes. This can either be done locally (for testing purposes) by simply executing test.sh, or in any other set of machines, if they are able to communicate among each other.

1. Depending on the architecture of the linux servers being used (default is amd64) execute:

`./compileLinux.sh`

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

