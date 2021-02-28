_This tool runs automatically with every Xcode build, thanks to a “Swiftlint” build phase. The following is just background information._

A _linter_ is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs. [SwiftLint](https://github.com/realm/SwiftLint) is practically the only linter for Swift.

- Installation
  - `brew install swiftlint`
- Configuration
  - Edit `.swiftlint.yml` to decide what [rules](https://github.com/realm/SwiftLint/blob/master/Rules.md) are active.
  - Use `swiftlint:disable` comments to disable specific rules inside a file. 
- Usage
  - Run `swiftlint`

---

Here is how to disable a specific rule using source code comments.

Comment | effect
--- | ---
`// swiftlint:disable force-unwrapping` | Disable the rule in the file.
`// swiftlint:disable:next force-unwrapping` | Disable the rule in the next line.
`// swiftlint:disable:previous force-unwrapping` | Disable the rule in the previous line.
