# curl -w

`curl -s -o /dev/null -w '%{http_code} %{time_total}\n' URL` prints just the status and timing.
