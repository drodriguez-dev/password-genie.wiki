# Password *Genie*rator
Solution to generate passwords using different algorithms: randomized, dictionary. The purpose of this project is to provide a way to generate easy to remember and type passwords but that are difficult to guess.

# The Solution
## Strategies
### Random Strategy
This strategy generates passwords using random letters, numbers, and special characters. The generated passwords will have the specified number of letters, numbers, and special characters. Uses `System.Random` to generate the random characters based on the options provided. Depending on the type of character:
- Letters: Random letters from the alphabet (ASCII 65-90, 97-122).
- Numbers: Random numbers from 0 to 9 (ASCII 48-57).
- Special characters: Random special characters from the ASCII table (32-47, 58-64, 91-93, 95, 123-125).
  - Group symbols: `()[]{}<>`
  - Mark symbols: `!@#$%^*+=|;:\"'?`
  - Separator symbols: `-_ /\&,` *(space is included here)*

### Dictionary Strategy
This strategy consists of a tree structure of letters that will be used to generate the words. The loader will build the tree structure using the words from the dictionary file. Every letter (node) will have a list of possible next letters, and the tree will be traversed to generate the words. The depth level defines how many letters will be traversed and then, the next letter will be chosen randomly from the list of possible next letters. The next letter will be chosen based on the keystroke order.

## Entropy
The [password entropy]([url](https://en.wikipedia.org/wiki/Password_strength)) is a measure of the password strength. The higher the entropy, the stronger the password. Because of the nature of the strategies, the entropy is calculated based on the number of options on each decision point. For example, in a two letters password and one number, the entropy should be calculated as `log2(52^2 x 10)`; but, because the characters are then shuffled the entropy is `log2(52^2 x 10 x 2 x 1)`.

Additionally, because the length of the passwords is variable and the dictonary tree is traversed randomly, every password will have different entropy. The final value is calculated for the average length of the generated passwords. 

The entropy will be shown when the `--Verbose` option is used.

# Road map
Check open issues with the tag "[enhacement](issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement+)".

# About the author
I am a self-taught software developer with a passion for creating useful applications that help people with recurrent tasks that can be done by a machine. This project was inspired because I needed a way to generate secure passwords that were easy to remember and type. I've realized words are easier to remember than random characters, so I've decided to create a way to generate passwords using fictional words from a dictionary file.

I hope you find this project useful and that it helps you.
