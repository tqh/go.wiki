Install a recent version of Go  
In your go tree:  
1. `cd src`
2. `GOOS=haiku GOARCH=amd64 ./bootstrap.bash`  
   This will create a directory next to your go tree called go-haiku-amd64-bootstrap.  
   You will need to delete this dir between every run.


Notes:
* Might need to change src/cmd/go/internal/work/init.go to use shared for Haiku as default for syscall lib. 
* Deal with src/cmd/internal/browser/browser.go later.

