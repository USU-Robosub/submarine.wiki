```
[platform]/
    [application]/
        [source files]
        [config files]
        [scripts]
    [device]/
        [application]/
             ...
[platform]/
    [application]/
        ...
[platform]/
    ...
...

bin/
    [scripts]
extern/
    [library]
utils/
    arduino/
        src/
        [config files]
        [scripts]
    cpp/
        ...
    javascript/
        ...

ThirdPartyNotices.txt
.travis.yml
LICENSE
README.md
```

## Platform
Each platform is for a different submarine/robot. The applications contained in each are specific to the hardware and layout of the given platform.

### Application
Each application is made from a small number of source files that use components found in the util libraries.

## Utils
The utils directory contains language specific components for use in platform applications. They are heavily unit tested.

## Extern
The extern directory contains any libraries or code from other sources.

## Bin
Used to run unit tests on Travis-CI.