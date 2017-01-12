File processing in Darknet is powerful thanks to our custom processing engine. End users get comprehensive file type support and a wide variety of interesting processes. Admins get an easy way to create and run their own processes on our cloud infrastructure.

## Authoring processes

Processes are composed of one or more commands. Here is an example command:

```shell
ffmpeg -i %(in_path)s -an -vf scale=%(size)s -frames:v 1 %(out_path)s/%(out_file)s.jpg
```

In this example, the variables are:

* in_path: required, the complete path of the input file
* out_path: required, the path of the output folder
* out_file: the basename of the input file
* size: custom variable

Using custom variables allows us to pass values into our commands. This allows commands to be re-usable, so multiple processes can use the same command with different settings. We use an `options` object for this:

```json
{"size": "200:-1"}
```

The value here uses ffmpeg syntax for a 200px wide image, but you can setup your variables however you like.

## Process commandments

Processes are run with these guarantees to ensure safety.

1. A process shall run in an environment that does not have access to the database
2. A process shall be able to do everything it needs to do with only the input files and the location of the output directory
3. All other integration and responsibilies will be handled by the wrapper process run in the environment of the worker