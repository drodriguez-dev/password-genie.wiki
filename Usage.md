## Generation usage
To use the console application, run the following command:
```bash
genpwd generate <strategy> [options]
```

### Strategies
- `random` - Generates passwords using random letters, numbers, and special characters.
- `dictionary` - Generates easy to remember and difficult to guess passwords using words from a dictionary file. The generated passwords will never include any of the words from the dictionary but fictional words using parts of the words from it.

## Options
These options can be passed as command line arguments when running the console application. Depending on the strategy, some options may not be available.

### Common Options
- `--NumberOfPasswords`, `-p`: Specifies the number of passwords to generate. Default value is `1`.
- `--Length`, `-l`: Specifies the length of the password (approximate). Default value is `12`.
- `--NumberOfNumbers`, `-n`: Specifies the number of numbers in the password. Default value is `1`.
- `--NumberOfSpecialCharacters`, `-s`: Specifies the number of special characters in the password. Default value is `1`.
- `--IncludeGroupSymbols`, `-sg`: Includes group symbols ('()[]{}<>') in the password. Default value is `true`.
- `--IncludeMarkSymbols`, `-sm`: Includes mark symbols ('!@#$%^*+=|;:\""?') in the password. Default value is `true`.
- `--IncludeSeparatorSymbols`, `-sp`: Includes separator symbols (' -_/\&,.') in the password. Default value is `true`.
- `--CustomSymbols`, `-sc`: Uses a custom set of symbols. All 'Include' options are ignored. Default value is an empty string.
- `--RemoveHighAsciiTable`, `-r`: Removes characters of the high ASCII table (128-255) from the password. Default value is `false`.

### Random Strategy Options
- `--NumberOfLetters`, `-c`: Specifies the number of letters in the password. Default value is `10`.

### Dictionary Strategy Options
- `--Dictionary`, `-d`: Specifies the dictionary file path to use for generating the password.
- `--NumberOfWords`, `-w`: Specifies the number of words for generating the password. Default value is `2`.
- `--AverageWordLength`, `-wl`: Specifies the average word length in the password. Default value is `6`.
- `--DepthLevel`, `-wd`: Specifies the depth level for the word generation. Default value is `3`.
- `--KeystrokeOrder`, `-ko`: Specifies the keystroke order for the word generation. Default value is `Random`.
  - `Random`: Keystrokes are generated in a random order.
  - `Alternating`: Keystrokes are generated in an alternating pattern between left and right sides of the keyboard.
  - `AlternatingWord`: Keystrokes are generated in an alternating pattern between left and right sides of the keyboard after each word.
  - `OnlyLeft`: Keystrokes are generated only from the left side of the keyboard.
  - `OnlyRight`: Keystrokes are generated only from the right side of the keyboard.

When the same hand is used for a word, the keystrokes will avoid using the same finger for consecutive characters.

## Examples
### Random Strategy
```bash
./genpwd generate random -p 5 -l 16 -n 2 -s 2 -c 12
```
```
D4,5e-iPhGxYlXzh
fL^63/vFvNKBwKzU
Pq,g-q88QBJXOnJV
LnT,iA8)4LfXjeSe
p06}eb@iOMuEnfIy
```
### Dictionary Strategy
```bash
./genpwd generate dictionary -d /usr/share/dict/words -p 5 -w 3 -wl 8 -wd 2
```
```
Devu+PloltrierkbMseo9
Vssiveig"NhespobHf3
Lerndojiur(BmDbrldgavg4
Ukuarfs$PshfNactrtweri1
Xosluoel"XyzafPaml7
```
### Author's favorite

```bash
./genpwd generate dictionary -d /usr/share/dict/words -p 10 -l 12 -w 2 -n 1 -s 1 -sc "-." -wl 6 -wd 4 -ko AlternatingStroke
```
```
Zoeheu.Gneu7
Yclepe.Ndod5
Hsuant.Jayan7
Dodoel-Zizy4
Blamsi.Epen4
Yblentor-Iwis5
Jahantix-Udog5
Giti-Zytheo4
Iantheya-Mzu9
Flanchau-Tnt5
```

## Extraction usage
With this application it's possible to create a word tree file to use it later in the generation process. Word tree files could be smaller than dictionary files, they contain a tree structure of letters with all of the possible letter sequences extracted from the dictionary.

### Options
- `--Input`, `-i`: File path for the dictionary file.
- `--Output`, `-o`: File path for the generated word tree file.
- `--Overwrite`, `-ow`: Overwrite the output file if it already exists.

```bash
./genpwd extract plain -i /usr/share/dict/words -o /home/user/pass-genie/word-tree.dat.gz
./genpwd generate dictionary -wt /home/user/pass-genie/word-tree.dat.gz -p 10 -l 12 -w 2 -n 1 -s 1 -sc "-." -wl 6 -wd 4 -ko AlternatingStroke
```