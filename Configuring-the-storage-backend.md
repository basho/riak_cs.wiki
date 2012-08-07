A lot of new Riak CS users forget to set the correct backend in Riak. It is not immediately obvious that this mistake has been made. A few suggestions to help people identify this problem:

## Riak CS should report this problem

After installing and starting all the different applications (riak, riak-cs, stanchion), the first step is to create a new user. With an incorrect backend the user sees the following:

```bash
curl http://127.0.0.1:8080/user --data "email=admin@basho.com&name=adminuser"
<html><head><title>500 Internal Server Error</title></head><body><h1>Internal Server Error</h1>The server encountered an error while processing this request:<br><pre>{error,{exit,{fatal,{{invalid_name,"<\"{\\\"p"},
                     {file,file_name_unknown},
                     {line,4},
                     {col,39}}},
             [{xmerl_scan,fatal,2},
              {xmerl_scan,scan_element,7},
              {xmerl_scan,scan_content,11},
              {xmerl_scan,scan_element,12},
              {xmerl_scan,scan_content,11},
              {xmerl_scan,scan_element,12},
              {xmerl_scan,scan_content,11},
              {xmerl_scan,scan_element,12}]}}</pre><P><HR><ADDRESS>mochiweb+webmachine web server</ADDRESS></body></html>
```

It is unclear that an incorrectly configured storage engine in Riak has caused this problem. The user would have to know to check the stanchion log files and be able to interpret the error messages in that log file.

Ideally, Riak CS should return a more informative error message regarding the storage_backend not being correctly configured in Riak. Perhaps all requests to Riak CS would fail and inform the user that Riak should be updated to correct the problem.

Additionally, it would be a better experience if the user could correct the Riak configuration and restart Riak without having to restart Riak CS. Riak CS currently crashes if the Riak instance it's configured to talk to is down.