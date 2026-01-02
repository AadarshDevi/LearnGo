# Download GO
1. Goto: https://go.dev/dl/
2. Choose correct OS
3. Download
4. Run installer
5. open terminal
6. run `go version`
7. [FOR WINDOWS] Add Go Vars
  1. GOTO: System Properties > Enviroment Variables
  2. In User variables for {your user} click "New"
  3. If go installed in default place,
    1. Variable Name: GOROOT
    2. Variable Value: C:\Program Files\Go
  4. click "Ok"
  5. Check if GOROOT and GOPATH are there in "User variables for {your user}"
  6. Check if "C:\Program Files\Go\bin" is in "System Variables > Path"

# Setup VSCode for GO
1. Download VSCode: https://code.visualstudio.com/
2. Download Extension: Go, by Go Team at Google

# Create a GO project
1. Choose a folder that will contain project files
2. Open Terminal: run `go mod init moduleName`
  1. ex: `go mod init helloworld`
4. create main.go
5. write go file
   ```go
    package main

    import "fmt"
    
    func main() {
    	fmt.Println("Hello World!")
    }
   ```

# Compile GO Project
1. Open Terminal: run `go build -o main.exe`
2. Run exe file: run `.\main.exe`




