## Summary on [Providing Options for Go Applications](https://sfxpt.wordpress.com/2015/06/16/providing-options-for-go-applications/)

Entrées before we get into wireframing:

  * [**Accessing Go command line parameters**](https://sfxpt.wordpress.com/2015/06/17/accessing-go-command-line-parameters/)  
which starts with `Args`
  * [**Passing options to Go from command line**](https://sfxpt.wordpress.com/2015/06/18/passing-options-to-go-from-command-line/)  
which focuses on the built-in command line parameters handling option, the built-in `flag` package.
  * [**TOML -- Go De Facto config file**](https://sfxpt.wordpress.com/2015/06/18/toml-go-de-facto-config-file/)  
which covers TOML, and also on overcoming its drawbacks
  * [**Beyond TOML, the Go's De Facto config file**](https://sfxpt.wordpress.com/2015/06/19/beyond-toml-the-gos-de-facto-config-file/)  
which introduce a package less well-known but get the job done nice and easily
  * [**Viper, Go configuration with fangs**](https://sfxpt.wordpress.com/2015/06/25/viper-go-configuration-with-fangs/)  
which, of course, touches upon `viper` and with a working example that works with `cobra` together, which you can't find elsewhere easily
  * [**EasyGen -- Universal code/text generator that is easy to use**](https://sfxpt.wordpress.com/2015/07/01/easygen-universal-codetext-generator-that-is-easy-to-use/) the highlight of  the mini series --- comparing to `easygen`, all above manual coding is too arduous and tedious.
  * [**Easygen is now coding itself**](https://sfxpt.wordpress.com/2015/07/04/easygen-is-now-coding-itself/) this an appendix to the mini series on how to provide options for Go applications, and doing it easily.
  * [**Showcasing the power of easygen with ffcvt**](https://sfxpt.wordpress.com/2015/08/02/showcasing-the-power-of-easygen-with-ffcvt/) another example of easygen, to auto generate command line parameters handling for [`​ffcvt`](https://github.com/suntong/ffcvt)
  * [**Easygen for viper and as a universal code/text generator**](http://suntong.github.io/blogs/2016/01/01/easygen---easy-to-use-universal-code/text-generator/#efcg), let `easygen` code your viper command line parameters handling for you.

<a name="auto-gen"/>

## Command line flag handling code auto-generation

<a name="showcase"/>

### Go Wireframe showcase 

First of all, this is what auto-generated help looks like. The program does nothing but to showcase what the wire framing can do:

```sh
$ wireframe
wire framing
Version 0.1.0 built on 2018-09-18

Tool to showcase wire-framing command line app fast prototype

Options:

  -h, --help        display help information 
  -c, --config      config file [=wireframe_cfg.json]

  -H, --host        host addr [=$HOST]
  -p, --port        listening port 

      --long        Now can use the \n to arrange parameters in groups
			Just like what is showing here, even with extreme long usage text that can spread across multiple lines [=$Demo]

  -D, --daemonize   daemonize the service 
  -v, --verbose     Verbose mode (Multiple -v options increase the verbosity) 


Commands:

  put   Upload into service
  get   Get from the service
```

This gives full help at root level.

There are also two sub-commands, which are:

```sh
$ wireframe put
Upload into service

Usage:
  wireframe put -i /tmp/f

Options:

  -h, --help        display help information 
  -c, --config      config file [=wireframe_cfg.json]

  -H, --host        host addr [=$HOST]
  -p, --port        listening port 

      --long        Now can use the \n to arrange parameters in groups
			Just like what is showing here, even with extreme long usage text that can spread across multiple lines [=$Demo]

  -D, --daemonize   daemonize the service 
  -v, --verbose     Verbose mode (Multiple -v options increase the verbosity) 

  -i, --input      *The file to upload from (mandatory)
```

The above gives sub-command `put` level help, and the next is for `get`:

```sh
$ wireframe get
Get from the service

Usage:
  wireframe get -o /tmp/f some more args

Options:

  -h, --help        display help information 
  -c, --config      config file [=wireframe_cfg.json]

  -H, --host        host addr [=$HOST]
  -p, --port        listening port 

      --long        Now can use the \n to arrange parameters in groups
			Just like what is showing here, even with extreme long usage text that can spread across multiple lines [=$Demo]

  -D, --daemonize   daemonize the service 
  -v, --verbose     Verbose mode (Multiple -v options increase the verbosity) 

  -i, --input      *The file to upload from (mandatory) 
  -o, --output      The output file (default: some file)
```

The above gives sub-command `get` level help.

Before we see how it runs, let's take a look at how to define and get all the above. Here is the single source of CLI definition for all above:

<a name="cli.yaml"/>

#### wireframe_cli.yaml

<details>

<summary>
wireframe_cli.yaml
</summary>

```yaml
# program name, name for the executable
ProgramName: wireframe
Authors: Myself <me@mine.org>

PackageName: main

Name: wireframe
Desc: "wire framing"
Text: Tool to showcase wire-framing command line app fast prototype
#NumOption: cli.AtLeast(1)
Style: cli.DenseNormalStyle
NumArg: cli.AtLeast(1)
Global: true
# this (Self) means that root option is using the self-config .json file
Self: true

#UsageLead: "Usage:\\n  wireframe [Options] dir [dirs...]"

Options:
  - Name: Self
    Type: '*rootT'
    Flag: c,config
    Usage: config file\n
    #Value: "$__EXEC_FILENAME.json"
    Value: wireframe_cfg.json

  - Name: Host
    Type: string
    Flag: H,host
    Usage: host addr
    Value: '$HOST'

  - Name: Port
    Type: int
    Flag: p,port
    Usage: listening port\n

  - Name: Demo
    Type: string
    Flag: long
    Usage: Now can use the \\n to arrange parameters in groups\n\t\t\tJust like what is showing here, even with extreme long usage text that can spread across multiple lines\n
    Value: '$Demo'

  - Name: Daemonize
    Type: bool
    Flag: D,daemonize
    Usage: daemonize the service

  - Name: Verbose
    Type: cli.Counter
    Flag: v,verbose
    Usage: Verbose mode (Multiple -v options increase the verbosity)\n

Command:

  - Name: put
    Desc: "Upload into service"
    Text: 'Usage:\n  wireframe put -i /tmp/f'
    #NumArg: cli.AtLeast(1)
    NumOption: cli.AtLeast(1)

    Options:
      - Name: Filei
        Type: '*clix.Reader'
        Flag: '*i,input'
        Usage: The file to upload from (mandatory)

  - Name: get
    Desc: Get from the service
    Text: 'Usage:\n  wireframe get -o /tmp/f mandatory some more args'
    NumArg: cli.AtLeast(1)
    #NumOption: cli.AtLeast(1)

    Options:
      - Name: Filei
        Type: '*clix.Reader'
        Flag: '*i,input'
        Usage: The file to upload from (mandatory)

      - Name: Fileo
        Type: '*clix.Writer'
        Flag: o,output
        Usage: 'The output file (default: some file)'
```

</details>

The above `yaml` definition is _all it takes_ to get a wire-framed Go code to start with. Click and expand to see the details.

Before we jump into the generate code itself, just take a look now what we will get out of the box first:

#### wireframe put

```sh
$ touch /tmp/f; wireframe put -i /tmp/f
[put]:
  &{Helper:{Help:false} Self:0xc420010240 Host:127.0.0.1 Port:8080 Daemonize:false Verbose:{value:0}}
  &{Filei:0xc4200d86c0}
  []
wireframe v 0.1.0. Upload into service
Copyright (C) 2018, Myself <me@mine.org>
```

This shows getting everything from the self-config file.

Note the value of `Host`, it is read from the `wireframe_cfg.json` self-config file.

```sh
$ HOST=10.0.0.1 wireframe put -i /tmp/f
[put]:
  &{Helper:{Help:false} Self:0xc42008c1c0 Host:10.0.0.1 Port:8080 Daemonize:false Verbose:{value:0}}
  &{Filei:0xc4200f2660}
  []
wireframe v 0.1.0. Upload into service
Copyright (C) 2018, Myself <me@mine.org>
```

This shows overriding settings from the self-config file using the environment variables. 

Note the value of `Host` now is taken from the environment variable, instead from the `wireframe_cfg.json` self-config file.

```sh
$ HOST=10.0.0.1 wireframe put -i /tmp/f -H 168.0.0.1
[put]:
  &{Helper:{Help:false} Self:0xc4200901c0 Host:168.0.0.1 Port:8080 Daemonize:false Verbose:{value:0}}
  &{Filei:0xc4200f6680}
  []
wireframe v 0.1.0. Upload into service
Copyright (C) 2018, Myself <me@mine.org>
```

This shows overriding settings on the command line. 

<a name="priorities"/>

#### CLI Parameter priorities

Note the value of `Host` now is taken from the command line. 

So the priority of setting the `Host` value is, from lowest priority to the highest:

1. self-config file
1. environment variable
1. command line

Three different levels.

#### wireframe get

```sh
$ HOST=10.0.0.1 wireframe get -o /tmp/f some more args
[get]:
  &{Helper:{Help:false} Self:0xc420090180 Host:10.0.0.1 Port:8080 Daemonize:false Verbose:{value:0}}
  &{Fileo:0xc4200f8680}
  [some more args]
wireframe v 0.1.0. Get from the service
Copyright (C) 2018, Myself <me@mine.org>
```

This just shows how to make use of the extra arguments passed from the command line. 

Note the setting is a bit different between `put` and `get` regarding what is mandatory on the command line. I.e., for `get`, there much be some extra command line arguments.

Basically, the above functionalities are what we can get _out of the box_ from the above [single source of CLI definition file](#cli.yaml) automatically, without a single line of customization code.


<a name="cli.auto-gen"/>

### Command line flag handling auto-generation

With the existing setup, to modify Command line arguments, there are only three steps involved:

1. First edit the `_cli.yaml` cli arguments definition file
1. Then do `go generate`
1. Finally do `go build`

The modification from the `_cli.yaml` file will now manifest in the newly built executable.


<a name="examples"/>

##  CLI handling auto-generation real life examples

As explained before, the above `wireframe` program does nothing but to showcase what the wire framing can do. 

Here are CLI handling auto-generation real life examples.

<a name="opensesame"/>

#### Example 1: OpenSesame

`OpenSesame` is for sharing files temporarily. If you have some big files that you don't want to host anywhere else, you can spin up `OpenSesame` to serve those shared files directly from your box using a random path/url, then close it down after the other party have grabbed them. The url is only good for one-time, and will become useless even if it leaked later.

This section will work through every steps how the program is created. 

1. [Initialize an empty project](https://github.com/suntong/OpenSesame/commit/70ef318ab9ad0fdacb131a84b4be7bfecc64d189).  
   The `_proj.yaml` file will later be used to 
   * [Create Repository in Github](https://github.com/go-easygen/wireframe#github-create-repo---create-repository-in-github)
   * [Create Release in Github](https://github.com/go-easygen/wireframe#github-create-release---create-release-in-github)
   * [Create Binary releases using CI/CD](https://github.com/go-easygen/wireframe#binary-releases)
1. [Initialize project wireframe](https://github.com/suntong/OpenSesame/commit/71be01c711a6110d5873323c3eb38985ffe9af90) using the standard Go `flag` package, by
   1. Edit the `_cli.yaml` cli arguments definition file
   1. Then do `go generate` (enabled [like this](https://github.com/suntong/OpenSesame/commit/af07c1acebf4002f79e57290244d1351685469ab)), or directly invoke the `_cliGen.sh` script
   1. Finally do `go build`
1. [Provide the initial OpenSesame functionality](https://github.com/suntong/OpenSesame/commit/45c16f97da8f3aa0614a69261c347c695c13cc1b)
1. [Update OpenSesame code to make use of the auto-generated cli wireframe](https://github.com/suntong/OpenSesame/commit/4e640c90f756d4f4c1169c9602f37a7846208d42)
1. The auto-generated cli wireframe code are not set in stones, they can later be further amended, just like the real-world cases. For e.g.
   * [Update cli definition](https://github.com/suntong/OpenSesame/commit/b5e96447f7d85a5e54763b8c5108eac1f5760836) of `port` value
   * [Update usage doc](https://github.com/suntong/OpenSesame/commit/177e34b3224abf84f1f27397b5d7dcce161d8aac)
   * [Enable `UsageSummary`](https://github.com/suntong/OpenSesame/commit/fec5406dacce680c8e7e802531d0b4aa13ed486b)
   * etc.

This finished a full `Initialize` -> `Make use` -> `More changes to cli definitions` cycle. 

The project also showcases the CI/CD features like,

1. [Add github CI/CD](https://github.com/suntong/OpenSesame/commit/219c54ef14229e5f0f0eb048ba6391adedb41d0f)
1. [Add travis with CI/CD to build into bintray bin & Debian repo](https://github.com/suntong/OpenSesame/commit/878d3724b425960552181e48a9712788b464c4b6)  
   In case you need further tweaking the `.travis.yml` file, here are more examples:
   * [Use go1.15 i.e. Go Module to fix travis CI/CD building](https://github.com/suntong/OpenSesame/commit/a1aa3f63431812501bf21d062c0ab88e6676afde)
   * [Remove `linux/386` arch to avoid gox `int` overflows failure](https://github.com/suntong/OpenSesame/commit/d50bd591475aff26a0ec5985adbc62facfc3511a) 
   * etc.

#### Example 2: FFCvt

- `FFCvt` is like `OpenSesame`, which uses nothing but the standard Go `flag` package for CLI handling. 
- It uses the same `easygen` template as `OpenSesame`, just 
- Defining CLI arguments in a [massive scale](https://github.com/suntong/ffcvt#-ffcvt). For any program that has so many CLI arguments, imagine that you need to build the CLI handling manually one by one. 

For further details, refer to [Showcasing the power of easygen with ffcvt](https://sfxpt.wordpress.com/2015/08/02/showcasing-the-power-of-easygen-with-ffcvt/) that auto generate command line parameters handling for [`​ffcvt`](https://github.com/suntong/ffcvt)


### Auto-generated Command line flag handling

Refer to

- [Command line flag handling code auto-generation](https://github.com/go-easygen/easygen#command-line-flag-handling-code-auto-generation), especially,
- the [cli based command line flag handling code auto-generation](https://github.com/go-easygen/easygen#cli-based).
- for the four different `UsageStyles` that can be used to control the `usage()` output, check out the [UsageStyle of package cli](https://github.com/go-easygen/wireframe/wiki/UsageStyle-of-package-cli) wiki.
