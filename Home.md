Welcome to the ubuntu wiki!


**Check PID that using port 8080**
lsof -n -i4TCP:8080 

or 

killPort() {
  PID=$(echo $(lsof -n -i4TCP:$1) | awk 'NR==1{print $11}')
  kill -9 $PID
}