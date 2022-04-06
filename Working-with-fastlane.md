## Install [Fastlane](https://docs.fastlane.tools/getting-started/ios/setup/)

```
$brew install fastlane
```

Init fastlane
```
$fastlane init
```
Edit file ``fastlane/Fastfile`
```
default_platform(:ios)

platform :ios do
  desc "Description of what the lane does"
  lane :custom_lane do
    # add actions here: https://docs.fastlane.tools/actions
  end

  lane :ui_test do
    scan(
        scheme: "XXX",
        clean: true,
        code_coverage: true,
        device: "iPhone 13",
        output_types: "html,junit",
        skip_build: true
    )
    xcov(
      workspace: "XXX.xcworkspace",
      scheme: "XXX",
      output_directory: "xcov_output"
    )
    gcovr(
      html: true,
      html_details: true,
      output: "./code-coverage/report.html"
    )
  end

end
```

Install [gcovr](https://gcovr.com/en/stable/installation.html)
```
$pip install gcovr
```

Run
```
$fastlane ui_test
```


## Testing with [Scan](https://docs.fastlane.tools/actions/scan/)
```
$fastlane scan init

Successfully created './Scanfile'. Open the file using a code editor.


$fastlane scan --help

$fastlane scan
```

**Edit `./Scanfile`**
```
# For more information about this configuration visit
# https://docs.fastlane.tools/actions/scan/#scanfile

# In general, you can use the options available
# fastlane scan --help

# Remove the # in front of the line to enable the option

# scheme("Example")

# open_report(true)

# clean(true)

# Enable skip_build to skip debug builds for faster test performance
skip_build(true)

```
