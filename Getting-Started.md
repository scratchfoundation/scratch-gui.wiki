[Smokey needs Your help to keep this documentation up to date!]

The staging version of the Scratch GUI, a.k.a. the to-be-released Scratch 3.0 Editor, can be viewed at https://llk.github.io/scratch-gui/.

![Scratch editor diagram](https://preview.ibb.co/nzitLv/diagramificatiojiggy.png)

The Scratch editor is built up modularly from several repos. Each can stand alone, but for development purposes you may need to make dependent changes in multiple repos at once. This guide covers how to link repos.

### Repos
You probably won't need all the repos. Clone the repo for the issue you are working on, and clone and link other repos as you need them.

The main ones are: 
* [GUI](https://github.com/LLK/scratch-gui) - the React-based front end 
* [VM](https://github.com/LLK/scratch-vm) - Manages state and does business logic. It sends the state to the GUI.
* [Scratch Blocks](https://github.com/LLK/scratch-blocks) - branched from [Blockly](https://developers.google.com/blockly/). This repo handles both the UI and logic for the portions of the editor that blocks appear in. Talks to the GUI, which often pipes things through to the VM.
* [Renderer](https://github.com/LLK/scratch-render) - WebGL-based handler of what appears in the stage area. The GUI tells this what to do.

There are also others, like scratch-storage and scratch-audio.

### Prereqs: 
- Node 8 (e.g. `brew install node`) <-- This recently said 6
    - If you have multiple versions of Node, you can switch between them using nvm on Mac or https://github.com/coreybutler/nvm-windows on windows
- Git (e.g. `brew install git`)
- GitHub account with SSH key set up

### Getting the GUI
1. Make a fork of [GUI](https://github.com/LLK/scratch-gui)
2. git clone your fork and `cd` into it
3. git remote add upstream https://github.com/LLK/scratch-gui.git
4. git config branch.develop.remote upstream (develop will be where you pull in changes from the official repo)
5. `npm install` - gets dependencies
6. `npm start` - starts local server which is hot reloaded
7. Open http://localhost:8601

### Getting the VM
1. Make a fork of [VM](https://github.com/LLK/scratch-vm)
2. git clone your fork and `cd` into it
3. git remote add upstream https://github.com/LLK/scratch-vm.git
4. git config branch.develop.remote upstream (develop will be where you pull in changes from the official repo)
2. `npm install` - gets dependencies
3. `npm run watch` - starts local server, and also will tell gui to reload if it changes
4. Playground which doesn't use GUI available at http://localhost:8073/playground/

### Same process as VM for render, audio, etc. 

### Slightly different for scratch-blocks
1. Make a fork of [Scratch blocks](https://github.com/LLK/scratch-blocks)
2. git clone your fork and `cd` into it
3. git remote add upstream https://github.com/LLK/scratch-blocks.git
4. git config branch.develop.remote upstream (develop will be where you pull in changes from the official repo)
2. `npm install` - gets dependencies -- If you run into the error 'Closure not found', follow the instructions on the [scratch-blocks wiki](https://github.com/LLK/scratch-blocks/wiki) to install the closure library.
3. `npm link`
4. INSTEAD OF `npm run watch`, you need to run `npm run prepublish` each time you make a change to scratch blocks that should be reflected in the GUI, then hard refresh. (No hot reloading)
5. INSTEAD OF having to run a server for testing, simply open file:///<your scratch-blocks repo>/tests/vertical_playground.html in a browser

### Linking repos
1. `cd` the dependency repo and run `npm link`
2. `cd` the GUI and run `npm link <dependency>`

## Example (Scratch GUI, VM and Blocks linked):
`mkdir Scratch`

`cd Scratch`

`git clone https://github.com/llk/scratch-gui # if making changes fork the project and check out your copy`

`git clone https://github.com/llk/scratch-vm # if making changes fork the project and check out your copy`

`git clone https://github.com/llk/scratch-blocks # if making changes fork the project and check out your copy`

`cd scratch-vm`

`npm install`

`npm link`

`npm run watch`

`cd ../scratch-blocks`

`npm install`

`npm link`

`cd ../scratch-gui`

`npm install`

`npm link scratch-vm scratch-blocks`

`npm start`

http://localhost:8601

