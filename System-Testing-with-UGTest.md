## System Testing with UGTest
is currently probably not working. but one might as well try. So:

create a top-level folder "tests" in your app and put a file called config.xml there. Running one test it should look like this:

`<scripts>

    <script path="[appfolder]/script.lua">

    <numProcs>1</numProcs>

    <config>

            <parameters>

                 <param name="-dim">1</param>

            </parameters>

    </config>

    </script>

</scripts>`

I have no clue how this is working, I haven't really looked at it yet, but [here](http://ug4.github.io/docs/page_unit_tests.html) is some sort of documentation how it was in the old version and this is more or less still the same.