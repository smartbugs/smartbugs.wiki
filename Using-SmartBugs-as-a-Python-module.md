SmartBugs can be used as a Python module and called from other Python scripts. For example, here's a Python script that uses SmartBugs to run the tool `conkas` on the contracts `samples/simple_dao.*`:

```python
import sb.smartbugs, sb.settings, sb.exceptions
if __name__ == "__main__":
    settings = sb.settings.Settings()
    settings.update({
        "tools": ["conkas"],
        "files": ["samples/simple_dao.*"],
        #"quiet": True # suppress output on stdout
    })
    try:
        sb.smartbugs.main(settings)
    except sb.exceptions.SmartBugsError as e:
        print(f"Something didn't work: {e}")

```