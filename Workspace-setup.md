1. Make a new folder in C:// and name it something like "Stm32Beamforming".
2. Open a terminal in the folder and git init a new repo.
3. Create a new repo on GitHub.
4. Set the remote origin to the GitHub repo with git set-upstream.
5. Add a README.md and a .gitignore.
6. Configure the terminal and add a .vscode folder with a settings.json file inside it.
7. Download MSYS2, the most recent release.
8. Add paths to reconfigure the default shell environment. Add one for Git Bash and one for MSYS2, so that you can toggle between them with the + in the right-hand corner of the terminal tab.
9. Download the arm-gnu-toolchain-15.2.rel1-mingw-w64-x86_64-arm-none-eabi package.
10. Extract all files and then go into the /bin folder. Save the path to the /bin folder for step 13 onward.
11. Copy the path to that folder, open your system environment variables, and create a new system environment variable in the "Path" section by clicking "New" and pasting the path you copied.
12. Make sure that Python 3 is downloaded.
13. Find the folder that python3.exe is located in and add it to your Path environment variables. Save the path on paper for step 13 onward.
14. Open MSYS2.
15. Download pacman.
16. Open an MSYS2 MinGW64 terminal and enter:

echo $PATH

17. If you don't see the bin folder for the compiler, use the commands:

a. nano /etc/profile

In the terminal, a sort of app-like thing will pop up with a bunch of options at the bottom. Click through to the bottom of the nano page using the keyboard down arrows until you get to the very bottom.

b. Add this to the bottom:

export PATH="$PATH:{thePathYouCopied}"

c. Add this beneath it:

export PATH="$PATH:{path to the python3.exe}"

Then click:

a. Ctrl+O to save  
b. Enter to confirm  
c. Ctrl+X to exit nano  

18. Kill the terminal and reopen a new one.
19. Now you can use the commands:

which arm-none-eabi-gcc

python3 --version

Valid responses will show you that those environment variables are now accessible in your MSYS2 environment.


Part B. Setting up the Git repo

1. Open your Git repo. You need a couple of folders. Create a main one for your application code, create an include folder to contain your .h files, and create a src folder to include the source code .c files.
2. Within src, create main.c.
3. Add a .gitignore to the root folder and put in the binaries we want to exclude from our Git commits automatically.
4. Within the app folder, create a new file called "Makefile". VS Code will already recognize this as special and label it with an M.

I forget where I got the rules.mk and the Makefile. I created them by reading the libopencm3 template repo, looking at the libopencm3 examples for STM32 in the examples repo, and referencing a repo I saw in a bare-metal C programming series.

There are certain flags in there that are especially important. Everything I know about libopencm3 I found on DeepWiki. This thing is super thorough. I just read the sections to get a sense of how libopencm3 works. 


Part 4. Back to the instructions

1. Git clone the libopencm3 repo as a submodule in your main root folder on C:/. Mine is "stm32beamforming".
2. Submodules are the way to go here. It makes you able to treat the libopencm3 repo separately from your app code, update it independently, and check out certain commits of it without affecting the rest of your Git repo. It is the way I saw it done in every resource, including the libopencm3 documentation. When you create one, a .gitmodules file will pop up automatically.
3. Once you've got the rules.mk in your root folder, and the other files including the whole submodule, open an MSYS2 MinGW64 terminal.

a. cd into the libopencm3 library.  
b. Enter "make" in the terminal. This will build the Makefile.  
c. Then cd .. back into your app and make that. You will have a successful make output: Stm32Beamforming.bin.