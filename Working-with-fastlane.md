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

## [Snapshot](https://docs.fastlane.tools/actions/capture_ios_screenshots/)

```
fastlane snapshot init

[✔] 🚀
✅  Successfully created SnapshotHelper.swift './fastlane/SnapshotHelper.swift'
✅  Successfully created new Snapfile at './fastlane/Snapfile'
-------------------------------------------------------
Open your Xcode project and make sure to do the following:
1) Add a new UI Test target to your project
2) Add the ./fastlane/SnapshotHelper.swift to your UI Test target
   You can move the file anywhere you want
3) Call `setupSnapshot(app)` when launching your app

  let app = XCUIApplication()
  setupSnapshot(app)
  app.launch()

4) Add `snapshot("0Launch")` to wherever you want to trigger screenshots
5) Add a new Xcode scheme for the newly created UITest target
6) Add a Check to enable the `Shared` box of the newly created scheme

More information: https://docs.fastlane.tools/getting-started/ios/screenshots/
```
