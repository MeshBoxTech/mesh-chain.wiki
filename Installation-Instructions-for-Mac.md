1）Install Go

        $ brew install go

2）Install git
	
        $ brew install git 

3）download the latest *mesh-chain* source code from the github 
	
        $ git clone https://github.com/MeshBoxTech/mesh-chain.git

4）Install by using source code

        $ cd mesh-chain
        $ make smc

If any error happens during the compiling and prompt message shows " lacking of the header file that is related to the Mac OS", you may try to install the xcode command-line tool before executing above commands:
	
        $ xcode-select --install

5） init 
	
        $ build/bin/smc init genesis.json

6） startup
	
        $ build/bin/smc console
