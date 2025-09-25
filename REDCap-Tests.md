Additional guidance for the REDCap Tests workflow.

## Configuring variables and secrets

The workflow is configured to use the *RC_COMMUNITY_USERNAME*, *RC_INSTALLED_VERSION* and
*USERS_NAMES* variables, and *RC_COMMUNITY_PASSWORD* secret by default. You can create these
variables and secrets in the repository or organization settings: *Secrets and Variables -> Actions*.
If you want to use different names in your repo/org settings then amend the names within the curly
braces (don't amend the name before the colon).

If you want to use additional secrets in the workflow, uncomment *SECRET1* and/or *SECRET2* and
amend *YOUR_SECRET_NAME* to the secret name you have used in your repo/org settings.

For example, if your installed REDCap version is in a variable called *RCVER* and you are using an
additonal secret called *MYSECRET*, you might amend the workflow variables and secrets as follows:
```yml
with:
  RC_COMMUNITY_USERNAME: ${{ vars.RC_COMMUNITY_USERNAME }}
    RC_INSTALLED_VERSION: ${{ vars.RCVER }}
    USERS_NAMES: ${{ vars.USERS_NAMES }}
  secrets:
    RC_COMMUNITY_PASSWORD: ${{ secrets.RC_COMMUNITY_PASSWORD }}
    SECRET1: ${{ secrets.MYSECRET }}
```

## Creating init.json

If you need to initialise the REDCap environment before you start running tests, you will need to
create an *init.json* file. This must be placed within the *tests* folder in your repository. This
JSON file must contain an array of objects where each object is an initialisation action. Each
action will be run sequentially.

A simple *init.json* to load an External Module from the current GitHub repository and run some
initialisation steps using selenium (contained in an *init.py* file) might look like this:
```json
[
  {
    "action" : "module",
    "source" : "this",
    "name" : "example_module"
  },
  {
    "action" : "selenium",
    "file" : "init.py"
  }
]
```
The different *init.json* actions are described below.

### module action
A `module` action will install an external module into the REDCap installation. You must specify the:
* `source` - this can be either
  * `this` (to use the current repository)
  * `github` (to download the module from a public repository elsewhere on GitHub)
* `name` - the module directory name

Where the source is `github` you will also need to specify:
* `repo` - the GitHub user/org name and repo name (e.g. `Nottingham-CTU/Advanced-Reports`)
* `version` (optional) - the release tag name corresponding to the module version you want to use
  (latest release if unspecified)

### selenium action
A `selenium` action will run a selenium/pytest file. The filename should not begin with `test_` nor
end with `_test.py` so that it does not get included in the testing stage. You must specify the:
* `file` - selenium/pytest file to run

### sql action
An `sql` action will run the SQL statements supplied. You must specify the:
* `sql` - SQL statement(s) as either a single string or an array of strings

### external-save action
An `external-save` action will configure the workflow to send the test output as a HTTP POST request
to a URL. The data will be sent as `application/json` content type. You must specify the:
* `url` - The URL to send the data to
* `data` - The data structure to use, this can be any valid JSON

You can include the following placeholders in the `url` or `data` properties:
* `[pdf-inst]` - the PDF output for the installed REDCap version
  (base64 encoded, can only be used in `data`)
* `[unit-version]` - the version of the unit being tested (can only be used in `data`)
* `[redcap-version]` - the REDCap version used (can only be used in `data`)
* `[secret-1]` - the value of the *SECRET1* secret
* `[secret-2]` - the value of the *SECRET2* secret

## Creating details.json

The *details.json* file is used to list test names and expected outcomes. It consists of a JSON array
of objects, where each object corresponds to a test file. A *details.json* file might look like this:
```json
[
  {
    "file" : "test_t01CreateeditSQLreport.py",
    "name" : "Create/edit SQL report",
    "expected" : "SQL reports can be created only by administrators"
  },
  {
    "file" : "test_t02SQLreportview.py",
    "name" : "SQL report view",
    "expected" : "Report is displayed correctly"
  }
]
```

## Customising PDF output

The workflow will generate a PDF file which will contain a summary of the tests run followed by a
detailed view of each test including a screenshot for each *click* and *send_keys* (type) command.
There are a few ways in which you can customise the output:

* Include *output_start.html* and *output_end.html* files in the *tests* folder<br>
  The workflow generates the PDF from HTML. Using these files allows overriding the default styles
  and provides some control over the final look and feel of the file.
* Using an `execute_script` (run script) command starting with `//SETDESC:`<br>
  Any text after the colon will replace the default text in the next screenshot.
* Using an `execute_script` (run script) command starting with `//SAVEDESC:`<br>
  Any text after the colon will be added to the PDF without a screenshot.
* Using a `send_keys` (type) command to type `SAVESCREENSHOT`<br>
  This will not enter the text but will instead add an additional screenshot of the target element.<br>
  Use `//SETDESC:` immediately before this to set the description for the screenshot.
* Using `execute_script` instead of `click`/`send_keys` to perform an action if you want to skip an
  automatic screenshot.