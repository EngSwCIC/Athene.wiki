## Athene
Athene is a simple web application written in ruby on rails, which you can upload and see videos online, via streaming. The purpose of this application is to provide a light streaming platform with the least bureaucracy.

### Contributing
You should read [readme](https://github.com/EngSwCIC/Athene/blob/master/README.md) file in our git homepage first, and check our branch police and documentation sections in this page.

### Developer team
|       Name      |         Email        |                  Github                 |
|-----------------|:--------------------:|:---------------------------------------:|
| João Sousa      | jpssousa97@gmail.com | [jpssousa](https://github.com/jpssousa) |
| Vitor Dellamora | vitormd96@gmail.com  | [VirusSSJ5](https://github.com/VirusSSJ5)   |
| Renan Medeiros  | renangodoimedeiros@gmail.com | [RenanZX](https://github.com/RenanZX)   |
| João Batista    | email                | [jpbrc](https://github.com/jpbrc) |
| Vinícius Aguiar | viniciusaguiarmonteiro@hotmail.com | [viniciusaguiarmonteiro](https://github.com/viniciusaguiarmonteiro) | 

## Branch policy
Branch master is the main branch on the project, all working features implemented must be
merged to master. If adding new features to the project, create a new branch naming it
after the feature theme you are planning to add. Branches should be named using
```snake-case``` convention. Commits messages do not have a pattern to be followed,
however keep up the common sense, do not write an essay.

## System architecture
The application follows the Model View Controller architecture with the Rails framework.
![rails mvc picture](https://github.com/EngSwCIC/Athene/blob/master/public/project-doc/rails_mvc.png?raw=true "Rails MVC")

## Use cases
The application works by the use cases shown below:
![athene use cases uml](https://github.com/EngSwCIC/Athene/blob/master/public/project-doc/UseCaseDiagram3.jpg?raw=true)

## Documentation
### Ruby Style Guide
- Use identation with 2 spaces (not tab).
- Keep the lines with a readable length, try not no exceed 100 characters.
- **NEVER** leave trailing whitespace.
- End files with a newline.
- Use spaces after operators, commas, colons, semicolons and around ```{ }```.
- No spaces after ```!```, ```[``` and ```(``` or before ```)```and ```]```.
- Use ```snake_case``` for methods and variables.
- Use ```CamelCase``` for classes and modules.
- Use ```SCREAMING_SNAKE_CASE```for constants.
- Methods that return boolean values should end with ```?```.
- Methods that modify the ```self``` object or arguments must end with ```!```.
- For more check [Ruby Style Guide](https://github.com/github/rubocop-github/blob/master/STYLEGUIDE.md).
