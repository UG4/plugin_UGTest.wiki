# Code Coverage with [gcovr](https://www.gcovr.com/en/stable/guide.html)

The tool to analyse code coverage is currently gcovr. For gcovr to work with ug4, you need to pass it $UG4_ROOT as your workspace and $UG4_ROOT/build as your object search path.

Minimal example `gcovr -r $UG4_ROOT UG4_ROOT/build `

+ --html-pretty detailed code coverage report (generates one file per file)
+ -x xml ouput
+ -v verbose
+ -o <file> set ouputfile
+ -r <dir> set root directory

+ -f <filter> include only file matching filter
+ -e <filter> exlude files matchin filter
+ --exclude-directory exlude all file in directories matching filter
All filter options can be declared multiple times

There is a configfile option, but it is experimental

## Usage in Jenkins
The xml output version of gcovr is readable by the jenkins plugin Cobertura.

`gcovr -v --gcov-executable "llvm-cov gcov" -x --exclude "tst_" --exclude-directories "tests" --exclude-directories "externals" -o "coveragereport_${JOB_NAME}_${BUILD_NUMBER}.xml" -r $WORKSPACE $WORKSPACE/build`

is the current command in use (excluding does not work).
