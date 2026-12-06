# About Python
> Python is a powerful, high-level scripting language that runs from top to bottom, which makes it easy to read and execute without needing to compile code first

best place to start [python docs](https://www.python.org/)

# Run python in docker
Running py in docker offers several key advantages for developers and DevOps engineers 

- Portability: Docker helps maintain portability, allowing you to run your application in a consistent environment regardless of the underlying host system

- Resolution of Version Conflicts: By using containers, you can run multiple versions of Python (e.g., Python 2 and Python 3) side-by-side without having to install them directly on your local machine or needing them to match the target server's version

Docker images for Python on [Docker Hub](https:#hub.docker.com/_/python)

run python with docker 

```sh
cd ./git-ignore/python
docker build --target dev . -t python
docker run -it -v ${PWD}:/work python sh

```

# Difference python and other language 
Here are a few key differences between Python and compiled languages like C# or Go:

**Scripting Language:** Python is a scripting language, meaning it executes code line-by-line from top to bottom. It does not require a compilation step to create executable assemblies before it can run.

**Indentation Rules:** Unlike many other languages that use brackets (for example, `{}`) to define the scope of functions or code blocks, Python relies strictly on indentation. If you break the indentation, Python considers the function or block to have ended.

**Environment Dependencies:** Because it is an interpreted scripting language, Python requires the Python runtime to be installed on the target machine where the script runs. This is one reason why using tools like Docker is advantageous, as it packages the required environment, ensuring portability and resolving potential version conflicts. 

## Fucntions

## Variable 
Python, a variable is essentially a container used to store data in the computer's memory so that it can be used or referenced later in your program