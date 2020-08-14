Welcome to the kubric wiki!

# Install python dependencies in local install (macOS/homebrew/cask)
```
alias blenderpip=/usr/local/Caskroom/blender/2.83.1/Blender.app/Contents/Resources/2.83/python/bin/pip3
bpip install -r requirements.txt
```

If you have problems with the pybullet, see https://github.com/bulletphysics/bullet3/issues/2989
Also note you need system level packages to be installed:

```
brew install libopenexr-dev
```