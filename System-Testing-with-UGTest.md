## System Testing with UGTest
is currently probably not working. but one might as well try. So:
# Only here to be somewhere

As far as i know, xml should look a little like:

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
[Here](http://ug4.github.io/docs/page_unit_tests.html) is some sort of documentation how it was in the old version and this is more or less still the same.