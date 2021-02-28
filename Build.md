### How to add images in the wiki

Add them to the Wiki directory, commit, push, and reference them with format `https://github.com/janodev/BoardSpike/raw/master/Wiki/name-of-the-file.png`

### Project structure

```
├── .git             
├── .gitignore       
├── .swiftformat     
├── .swiftlint.yml   
├── Bikini           
├── Bikini.xcodeproj 
├── BikiniTests      
├── BikiniUITests    
├── Build            
├── Makefile         
├── README.md        
└── Scripts           
```

### Software you may need

- [[Git|git]]
- [[Jazzy|jazzy]]
- [[SwiftLint|swiftlint]]
- [[SwiftFormat|swiftformat]]

To install it, first install [Homebrew](https://brew.sh/), then run
```bash
brew install ruby git swiftformat swiftlint
gem install jazzy
```