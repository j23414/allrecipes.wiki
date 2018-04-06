**fetch the github repo**

```
$ git clone https://github.com/j23414/allrecipes.git
```

**install dependencies**

* python3 - [Anaconda](https://www.anaconda.com/download/) recommended
* python3 modules: selenium, numpy
    ```
    $ python3 -m pip install selenium
    $ python3 -m pip install numpy
    ```
* [Firefox](https://www.mozilla.org/en-US/firefox/new/)
* [geckodriver](https://github.com/mozilla/geckodriver/releases) - place executable in `PATH`
    
    Either drag and drop geckodriver to a folder in the `PATH` or add the geckodriver folder to the `PATH`.

    On Windows, using Windows PowerShell, list path folders using `$env:path -split ";"`
    ```
    prompt> $env:path -split ";"
    C:\Windows\system32
    C:\Windows
    C:\Windows\System32\Wbem
    C:\Windows\System32\WindowsPowerShell\v1.0\
    C:\Program Files (x86)\NVIDIA Corporation\PhysX\Common
    ...
    ```

    On Mac or Linux, list path folders using `echo $PATH`
    ```
    prompt> echo $PATH | tr ':' '\n'
    /anaconda3/bin
    /usr/local/bin
    /bin
    ...
    ```
