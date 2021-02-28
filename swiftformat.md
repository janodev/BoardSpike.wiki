_This tool runs automatically with every Xcode build, thanks to a “Swiftformat” build phase. The following is just background information._

[SwiftFormat](https://github.com/nicklockwood/SwiftFormat) is a code library and command-line tool for reformatting swift code. 

- Installation
  - `brew install swiftformat`
- Configuration
  - Edit `.swiftformat` to decide what rules are active.
  - Run `swiftformat --rules` to see the available [rules](https://github.com/nicklockwood/SwiftFormat/blob/master/Rules.md). 
- Usage
  - Run `swiftformat .`
  - Run `swiftformat --options` to see the available options.
  - Run `swiftformat --ruleinfo linebreaks` to show information about a specific rule.

There is a file `.swift-version` that indicates the Swift language version. It’s used by swiftformat to enable certain rules.

---

Here is how to disable a specific rule using source code comments.

Comment | effect
--- | ---
`// swiftformat:disable linebreaks` | Disable the rule(s) in the file.
`// swiftformat:disable:next linebreaks` | Disable the rule(s) in the next line.
`// swiftformat:disable all` | Disable all rules.
`// swiftformat:enable all` | Enable all rules.

---

Trick: remove all blank lines. This will eliminate blank lines between variables and inside methods.
```bash
# remove blank lines beetween braces
find . -name "*.swift" -type f -exec sed -i '/^[[:space:]]*$/d' '{}' \;

# adds a blank line between methods, removes comment header, set indent to four
swiftformat sources --allman false --comments ignore --header strip --indent 4
```

Trick: set a header for all files.
```bash
--header "{file}\nCopyright (c) {year} Foobar Industries\nCreated by John Smith on {created}."
```