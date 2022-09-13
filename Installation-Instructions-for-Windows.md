Installing on Windows：

1）Install by using binary file：
	
        1）download the binary file from http://
        2）decompress the file "smc-windows-4.0-amd64.zip" and and extract it to "c:\Users\xxx"
        3）start the cmd window
        4）init the program
		c:\Users\xxx> smc init genesis.json 
        5）run the program
		c:\Users\xxx> smc console

2）Install by using source code

	1）First of all, you need to install a package management software for Windows named "chocolatey". Please refer to https://chocolatey.org for Installation method.
	2）Install git, golang, mingw by using chocolatey
		c:\Users\xxx> choco install git
		c:\Users\xxx> choco install golang 
		c:\Users\xxx> choco install mingw

	3）Set environment variables {GOPATH} of golang：
		c:\Users\xxx> mkdir {GOPATH}
		c:\Users\xxx> set "GOPATH={GOPATH}"
		c:\Users\xxx> set "Path={GOPATH}\bin;%Path%"
	4）download the source on the git： 
		c:\Users\xxx> cd {GOPATH}
		{GOPATH}> mkdir src\github.com\MeshBoxTech\
		{GOPATH}> cd src\github.com\MeshBoxTech\
		...\MeshBoxTech> git clone https://github.com/MeshBoxTech/mesh-chain.git
	5）compile source code：
		...\MeshBoxTech> cd mesh-chain
		...\MeshBoxTech> go install -v ./cmd/...
        6）ini the program：
		c:\Users\xxx>smc init genesis.json
	7）run the program：
		c:\Users\xxx>smc console
