* goal
  * regular expression syntax / accepted by 
    * RE2
    * PCRE,
    * PERL,
    * VIM

* Regular expressions
  * notation / 👀describe sets of character strings👀
    * if particular string is | regular expression's set -> regular expression matches the string
  * if you alternate OR concatenate 2 regular expressions -> new regular expression
    * _Example:_
      * if `e1` matches `s` & `e2` matches `t` ->
        * `e1 | e2` matches `s | t`
        * `e1e2` matches `st`

* characters
  * match themselves

* metacharacters
  * ❌NOT match themselves❌
    * if you want to match -> escape it (`\`)
      * _Example:_ `\+`
  * are
    * `.`
      * ANY character, BUT ONLY 1!
    * `|`
      * OR
    * `()`
      * grouping
    * `[]`
      * character class 
      * `[character1,character2,...]`
    * `^`
      * anchor | beginning of text / line
    * `$`
      * anchor | end of text / line
  * 👀repetition operators 👀 
    * `*` 
      * `someCharacter*`
        * \>= 0 repetitions of `someCharacter`
    * `+`
      * `someCharacter+`
        * \>= 1 repetitions of `someCharacter`
    * `?`
      * `someCharacter?`
        * 0 OR 1 repetition of `someCharacter`
    * `{integerSpecificRepetitions}`
      * `someCharacter{integerSpecificRepetitions}`
        * `integerSpecificRepetitions` of `someCharacter`

* operator precedence / 
  * weakest -- to -- strongest binding
    * alternation
    * concatenation
    * repetition operators
  * if you want to alter -> use explicit parentheses
    * _Examples:_ 
      * `ab|cd` == `(ab)|(cd)`
      * `ab*` == `a(b*)`

* `egrep`
  * Unix regular expression syntax
  * uses
    * describe ALL regular languages

* regular language
  * == set of strings / can be matched 
    * -- , via 1! pass, through the -- text 
    * using ONLY a fixed amount of memory

* Newer regular expression facilities
  * (_Example:_ | Perl)
  * have added
    * operators & escape sequences
      * pros
        * regular expressions more concise
      * cons
        * more cryptic
        * NOT more powerful

* regular expression syntax / accepted by RE2
  * == subset of regular expression syntax / accepted by PCRE
  * [caveats](https://swtch.com/~rsc/regexp/regexp3.html#caveats)

| single-character expressions                                                              | examples       |
|-------------------------------------------------------------------------------------------|----------------|
| ANY character / <br/> if s=false -> NO include newline <br/> if s=true -> include newline | `.`            |
| character class                                                                           | `[xyz]`        |
| negated character class                                                                   | `[^xyz]`       |
| Perl character class [(link)](#perl)                                                      | `\d`           |
| negated Perl character class                                                              | `\D`           |
| ASCII character class [(link)](#ascii)                                                    | `[[:alpha:]]`  |
| negated ASCII character class                                                             | `[[:^alpha:]]` |
| Unicode character class (one-letter name)                                                 | `\pN`          |
| Unicode character class                                                                   | `\p{Greek}`    |
| negated Unicode character class (one-letter name)                                         | `\PN`          |
| negated Unicode character class                                                           | `\P{Greek}`    |


|        | Composites              |
|--------|-------------------------|
| `xy`   | `x` followed by `y`     |
| `x\|y` | `x` or `y` (prefer `x`) |


|           | Repetitions                                  |
|-----------|----------------------------------------------|
| `x*`      | \>=0 times `x`                               |
| `x+`      | \>=1 times `x`                               |
| `x?`      | zero or one `x`, prefer one                  |
| `x{n,m}`  | `n` or `n`+1 or ... or `m` `x`, prefer more  |
| `x{n,}`   | `n` or more `x`, prefer more                 |
| `x{n}`    | exactly `n` `x`                              |
| `x*?`     | zero or more `x`, prefer fewer               |
| `x+?`     | one or more `x`, prefer fewer                |
| `x??`     | zero or one `x`, prefer zero                 |
| `x{n,m}?` | `n` or `n`+1 or ... or `m` `x`, prefer fewer |
| `x{n,}?`  | `n` or more `x`, prefer fewer                |
| `x{n}?`   | exactly `n` `x`                              |
| `x{}`     | (≡ `x*`) *(NOT SUPPORTED)* *VIM*             |
| `x{-}`    | (≡ `x*?`) *(NOT SUPPORTED)* *VIM*            |
| `x{-n}`   | (≡ `x{n}?`) *(NOT SUPPORTED)* *VIM*          |
| `x=`      | (≡ `x?`) *(NOT SUPPORTED)* *VIM*             |


* Implementation restriction
  * counting forms reject forms / create a minimum or maximum repetition count > 1000
    * _Example:_ `x{n,m}`, `x{n,}`, and `x{n}` 
    * ❌NOT apply | unlimited repetitions❌

|             | Possessive repetitions                              |
|-------------|-----------------------------------------------------|
| `x*+`       | zero or more `x`, possessive *(NOT SUPPORTED)*      |
| `x++`       | one or more `x`, possessive *(NOT SUPPORTED)*       |
| `x?+`       | zero or one `x`, possessive *(NOT SUPPORTED)*       |
| `x{n,m}+`   | `n` or ... or `m` `x`, possessive *(NOT SUPPORTED)* |
| `x{n,}+`    | `n` or more `x`, possessive *(NOT SUPPORTED)*       |
| `x{n}+`     | exactly `n` `x`, possessive *(NOT SUPPORTED)*       |


|                  | Grouping                                                      |
|------------------|---------------------------------------------------------------|
| `(re)`           | numbered capturing group (submatch)                           |
| `(?P<name>re)`   | named & numbered capturing group (submatch)                   |
| `(?<name>re)`    | named & numbered capturing group (submatch)                   |
| `(?'name're)`    | named & numbered capturing group (submatch) *(NOT SUPPORTED)* |
| `(?:re)`         | non-capturing group                                           |
| `(?flags)`       | set flags within current group; non-capturing                 |
| `(?flags:re)`    | set flags during re; non-capturing                            |
| `(?#text)`       | comment *(NOT SUPPORTED)*                                     |
| `(?\|x\|y\|z)`   | branch numbering reset *(NOT SUPPORTED)*                      |
| `(?>re)`         | possessive match of `re` *(NOT SUPPORTED)*                    |
| `re@>`           | possessive match of `re` *(NOT SUPPORTED)* *VIM*              |
| `%(re)`          | non-capturing group *(NOT SUPPORTED)* *VIM*                   |


|     | Flags                                                                                                                              |
|-----|------------------------------------------------------------------------------------------------------------------------------------|
| `i` | case-insensitive <br/> by default, false                                                                                           |
| `m` | multi-line mode <br/> `^` and `$` match <br/> &nbsp;&nbsp; begin/end line <br/> &nbsp;&nbsp; begin/end text <br/> by default, false |
| `s` | let `.` match `\n` <br/> by default, false                                                                                         |
| `U` | ungreedy: swap meaning of `x*` and `x*?`, `x+` and `x+?`, etc (default false)                                                      |

* Flag syntax
  * `xyz`
    * set
  * `-xyz`
    * clear
  * `xy-z`
    * set `xy`
    * clear `z`

* Empty strings
  * == NO use text characters
  * == 👀empty positions BETWEEN characters👀

|             | Empty strings                                                                  |
|-------------|--------------------------------------------------------------------------------|
| `^`         | at beginning of text or line (`m`=true)                                        |
| `$`         | at end of text (== `\z`, != `\Z`) or line (`m`=true)                           |
| `\A`        | at beginning of text                                                           |
| `\b`        | at ASCII word boundary (`\w` on one side and `\W`, `\A`, or `\z` on the other) |
| `\B`        | not at ASCII word boundary                                                     |
| `\g`        | at beginning of subtext being searched *(NOT SUPPORTED)* *PCRE*                |
| `\G`        | at end of last match *(NOT SUPPORTED)* *PERL*                                  |
| `\Z`        | at end of text, or before newline at end of text *(NOT SUPPORTED)*             |
| `\z`        | at end of text                                                                 |
| `(?=re)`    | before text matching `re` *(NOT SUPPORTED)*                                    |
| `(?!re)`    | before text not matching `re` *(NOT SUPPORTED)*                                |
| `(?<=re)`   | after text matching `re` *(NOT SUPPORTED)*                                     |
| `(?<!re)`   | after text not matching `re` *(NOT SUPPORTED)*                                 |
| `re&`       | before text matching `re` *(NOT SUPPORTED)* *VIM*                              |
| `re@=`      | before text matching `re` *(NOT SUPPORTED)* *VIM*                              |
| `re@!`      | before text not matching `re` *(NOT SUPPORTED)* *VIM*                          |
| `re@<=`     | after text matching `re` *(NOT SUPPORTED)* *VIM*                               |
| `re@<!`     | after text not matching `re` *(NOT SUPPORTED)* *VIM*                           |
| `\zs`       | sets start of match (= \K) *(NOT SUPPORTED)* *VIM*                             |
| `\ze`       | sets end of match *(NOT SUPPORTED)* *VIM*                                      |
| `\%^`       | beginning of file *(NOT SUPPORTED)* *VIM*                                      |
| `\%$`       | end of file *(NOT SUPPORTED)* *VIM*                                            |
| `\%V`       | on screen *(NOT SUPPORTED)* *VIM*                                              |
| `\%#`       | cursor position *(NOT SUPPORTED)* *VIM*                                        |
| `\%'m`      | mark `m` position *(NOT SUPPORTED)* *VIM*                                      |
| `\%23l`     | in line 23 *(NOT SUPPORTED)* *VIM*                                             |
| `\%23c`     | in column 23 *(NOT SUPPORTED)* *VIM*                                           |
| `\%23v`     | in virtual column 23 *(NOT SUPPORTED)* *VIM*                                   |



<table>
<tr><th></th><th>Escape sequences</th></tr>
<tr><td><code>\a</code></td><td>bell (≡ <code>\007</code>)</td></tr>
<tr><td><code>\f</code></td><td>form feed (≡ <code>\014</code>)</td></tr>
<tr><td><code>\t</code></td><td>horizontal tab (≡ <code>\011</code>)</td></tr>
<tr><td><code>\n</code></td><td>newline (≡ <code>\012</code>)</td></tr>
<tr><td><code>\r</code></td><td>carriage return (≡ <code>\015</code>)</td></tr>
<tr><td><code>\v</code></td><td>vertical tab character (≡ <code>\013</code>)</td></tr>
<tr><td><code>\*</code></td><td>literal <code>*</code>, for any punctuation character <code>*</code></td></tr>
<tr><td><code>\123</code></td><td>octal character code (up to three digits)</td></tr>
<tr><td><code>\x7F</code></td><td>hex character code (exactly two digits)</td></tr>
<tr><td><code>\x{10FFFF}</code></td><td>hex character code</td></tr>
<tr><td><code>\C</code></td><td>match a single byte even in UTF-8 mode</td></tr>
<tr><td><code>\Q...\E</code></td><td>literal text <code>...</code> even if <code>...</code> has punctuation</td></tr>
<tr><td><font color='#808080'><code>\1</code></font></td><td>backreference <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\b</code></font></td><td>backspace <small>(NOT SUPPORTED)</small> (use <code>\010</code>)</td></tr>
<tr><td><font color='#808080'><code>\cK</code></font></td><td>control char ^K <small>(NOT SUPPORTED)</small> (use <code>\001</code> etc)</td></tr>
<tr><td><font color='#808080'><code>\e</code></font></td><td>escape <small>(NOT SUPPORTED)</small> (use <code>\033</code>)</td></tr>
<tr><td><font color='#808080'><code>\g1</code></font></td><td>backreference <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\g{1}</code></font></td><td>backreference <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\g{+1}</code></font></td><td>backreference <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\g{-1}</code></font></td><td>backreference <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\g{name}</code></font></td><td>named backreference <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\g&lt;name&gt;</code></font></td><td>subroutine call <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\g'name'</code></font></td><td>subroutine call <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\k&lt;name&gt;</code></font></td><td>named backreference <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\k'name'</code></font></td><td>named backreference <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\lX</code></font></td><td>lowercase <code>X</code> <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\ux</code></font></td><td>uppercase <code>x</code> <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\L...\E</code></font></td><td>lowercase text <code>...</code> <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\K</code></font></td><td>reset beginning of <code>$0</code> <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\N{name}</code></font></td><td>named Unicode character <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\R</code></font></td><td>line break <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\U...\E</code></font></td><td>upper case text <code>...</code> <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\X</code></font></td><td>extended Unicode sequence <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\%d123</code></font></td><td>decimal character 123 <small>(NOT SUPPORTED)</small> <small>VIM</small></td></tr>
<tr><td><font color='#808080'><code>\%xFF</code></font></td><td>hex character FF <small>(NOT SUPPORTED)</small> <small>VIM</small></td></tr>
<tr><td><font color='#808080'><code>\%o123</code></font></td><td>octal character 123 <small>(NOT SUPPORTED)</small> <small>VIM</small></td></tr>
<tr><td><font color='#808080'><code>\%u1234</code></font></td><td>Unicode character 0x1234 <small>(NOT SUPPORTED)</small> <small>VIM</small></td></tr>
<tr><td><font color='#808080'><code>\%U12345678</code></font></td><td>Unicode character 0x12345678 <small>(NOT SUPPORTED)</small> <small>VIM</small></td></tr>
</table>

<table>
<tr><th></th><th>Character class elements</th></tr>
<tr><td><code>x</code></td><td>single character</td></tr>
<tr><td><code>A-Z</code></td><td>character range (inclusive)</td></tr>
<tr><td><code>\d</code></td><td>Perl character class</td></tr>
<tr><td><code>[:foo:]</code></td><td>ASCII character class <code>foo</code></td></tr>
<tr><td><code>\p{Foo}</code></td><td>Unicode character class <code>Foo</code></td></tr>
<tr><td><code>\pF</code></td><td>Unicode character class <code>F</code> (one-letter name)</td></tr>
</table>

<table>
<tr><th></th><th>Named character classes as character class elements</th></tr>
<tr><td><code>[\d]</code></td><td>digits (≡ <code>\d</code>)</td></tr>
<tr><td><code>[^\d]</code></td><td>not digits (≡ <code>\D</code>)</td></tr>
<tr><td><code>[\D]</code></td><td>not digits (≡ <code>\D</code>)</td></tr>
<tr><td><code>[^\D]</code></td><td>not not digits (≡ <code>\d</code>)</td></tr>
<tr><td><code>[[:name:]]</code></td><td>named ASCII class inside character class (≡ <code>[:name:]</code>)</td></tr>
<tr><td><code>[^[:name:]]</code></td><td>named ASCII class inside negated character class (≡ <code>[:^name:]</code>)</td></tr>
<tr><td><code>[\p{Name}]</code></td><td>named Unicode property inside character class (≡ <code>\p{Name}</code>)</td></tr>
<tr><td><code>[^\p{Name}]</code></td><td>named Unicode property inside negated character class (≡ <code>\P{Name}</code>)</td></tr>
</table>

<a name="perl"></a>
<table>
<tr><th></th><th>Perl character classes (all ASCII-only)</th></tr>
<tr><td><code>\d</code></td><td>digits (≡ <code>[0-9]</code>)</td></tr>
<tr><td><code>\D</code></td><td>not digits (≡ <code>[^0-9]</code>)</td></tr>
<tr><td><code>\s</code></td><td>whitespace (≡ <code>[\t\n\f\r ]</code>)</td></tr>
<tr><td><code>\S</code></td><td>not whitespace (≡ <code>[^\t\n\f\r ]</code>)</td></tr>
<tr><td><code>\w</code></td><td>word characters (≡ <code>[0-9A-Za-z_]</code>)</td></tr>
<tr><td><code>\W</code></td><td>not word characters (≡ <code>[^0-9A-Za-z_]</code>)</td></tr>
<tr><td><font color='#808080'><code>\h</code></font></td><td>horizontal space <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\H</code></font></td><td>not horizontal space <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\v</code></font></td><td>vertical space <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>\V</code></font></td><td>not vertical space <small>(NOT SUPPORTED)</small></td></tr>
</table>

|                | ASCII character classes                                                    |
|----------------|----------------------------------------------------------------------------|
| `[[:alnum:]]`  | alphanumeric (≡ `[0-9A-Za-z]`)                                             |
| `[[:alpha:]]`  | alphabetic (≡ `[A-Za-z]`)                                                  |
| `[[:ascii:]]`  | ASCII (≡ `[\x00-\x7F]`)                                                    |
| `[[:blank:]]`  | blank (≡ `[\t ]`)                                                          |
| `[[:cntrl:]]`  | control (≡ `[\x00-\x1F\x7F]`)                                              |
| `[[:digit:]]`  | digits (≡ `[0-9]`)                                                         |
| `[[:graph:]]`  | graphical (≡ `[!-~]` ≡ `[A-Za-z0-9!"#$%&'()*+,\-./:;<=>?@[\\\]^_`{ \|}~]`) |
| `[[:lower:]]`  | lower case (≡ `[a-z]`)                                                     |
| `[[:print:]]`  | printable (≡ `[ -~]` ≡ `[ [:graph:]]`)                                     |
| `[[:punct:]]`  | punctuation (≡ `[!-/:-@[-`{-~]`)                                           |
| `[[:space:]]`  | whitespace (≡ `[\t\n\v\f\r ]`)                                             |
| `[[:upper:]]`  | upper case (≡ `[A-Z]`)                                                     |
| `[[:word:]]`   | word characters (≡ `[0-9A-Za-z_]`)                                         |
| `[[:xdigit:]]` | hex digit (≡ `[0-9A-Fa-f]`)                                                |


<table>
<tr><th></th><th>Unicode character class names--general category</th></tr>
<tr><td><code>C</code></td><td>other</td></tr>
<tr><td><code>Cc</code></td><td>control</td></tr>
<tr><td><code>Cf</code></td><td>format</td></tr>
<tr><td><font color='#808080'><code>Cn</code></font></td><td>unassigned code points <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><code>Co</code></td><td>private use</td></tr>
<tr><td><code>Cs</code></td><td>surrogate</td></tr>
<tr><td><code>L</code></td><td>letter</td></tr>
<tr><td><font color='#808080'><code>LC</code></font></td><td>cased letter <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><font color='#808080'><code>L&amp;</code></font></td><td>cased letter <small>(NOT SUPPORTED)</small></td></tr>
<tr><td><code>Ll</code></td><td>lowercase letter</td></tr>
<tr><td><code>Lm</code></td><td>modifier letter</td></tr>
<tr><td><code>Lo</code></td><td>other letter</td></tr>
<tr><td><code>Lt</code></td><td>titlecase letter</td></tr>
<tr><td><code>Lu</code></td><td>uppercase letter</td></tr>
<tr><td><code>M</code></td><td>mark</td></tr>
<tr><td><code>Mc</code></td><td>spacing mark</td></tr>
<tr><td><code>Me</code></td><td>enclosing mark</td></tr>
<tr><td><code>Mn</code></td><td>non-spacing mark</td></tr>
<tr><td><code>N</code></td><td>number</td></tr>
<tr><td><code>Nd</code></td><td>decimal number</td></tr>
<tr><td><code>Nl</code></td><td>letter number</td></tr>
<tr><td><code>No</code></td><td>other number</td></tr>
<tr><td><code>P</code></td><td>punctuation</td></tr>
<tr><td><code>Pc</code></td><td>connector punctuation</td></tr>
<tr><td><code>Pd</code></td><td>dash punctuation</td></tr>
<tr><td><code>Pe</code></td><td>close punctuation</td></tr>
<tr><td><code>Pf</code></td><td>final punctuation</td></tr>
<tr><td><code>Pi</code></td><td>initial punctuation</td></tr>
<tr><td><code>Po</code></td><td>other punctuation</td></tr>
<tr><td><code>Ps</code></td><td>open punctuation</td></tr>
<tr><td><code>S</code></td><td>symbol</td></tr>
<tr><td><code>Sc</code></td><td>currency symbol</td></tr>
<tr><td><code>Sk</code></td><td>modifier symbol</td></tr>
<tr><td><code>Sm</code></td><td>math symbol</td></tr>
<tr><td><code>So</code></td><td>other symbol</td></tr>
<tr><td><code>Z</code></td><td>separator</td></tr>
<tr><td><code>Zl</code></td><td>line separator</td></tr>
<tr><td><code>Zp</code></td><td>paragraph separator</td></tr>
<tr><td><code>Zs</code></td><td>space separator</td></tr>
</table>

<table>
<tr><th>Unicode character class names--scripts</th></tr>
<tr><td><code>Adlam</code></td></tr>
<tr><td><code>Ahom</code></td></tr>
<tr><td><code>Anatolian_Hieroglyphs</code></td></tr>
<tr><td><code>Arabic</code></td></tr>
<tr><td><code>Armenian</code></td></tr>
<tr><td><code>Avestan</code></td></tr>
<tr><td><code>Balinese</code></td></tr>
<tr><td><code>Bamum</code></td></tr>
<tr><td><code>Bassa_Vah</code></td></tr>
<tr><td><code>Batak</code></td></tr>
<tr><td><code>Bengali</code></td></tr>
<tr><td><code>Bhaiksuki</code></td></tr>
<tr><td><code>Bopomofo</code></td></tr>
<tr><td><code>Brahmi</code></td></tr>
<tr><td><code>Braille</code></td></tr>
<tr><td><code>Buginese</code></td></tr>
<tr><td><code>Buhid</code></td></tr>
<tr><td><code>Canadian_Aboriginal</code></td></tr>
<tr><td><code>Carian</code></td></tr>
<tr><td><code>Caucasian_Albanian</code></td></tr>
<tr><td><code>Chakma</code></td></tr>
<tr><td><code>Cham</code></td></tr>
<tr><td><code>Cherokee</code></td></tr>
<tr><td><code>Chorasmian</code></td></tr>
<tr><td><code>Common</code></td></tr>
<tr><td><code>Coptic</code></td></tr>
<tr><td><code>Cuneiform</code></td></tr>
<tr><td><code>Cypriot</code></td></tr>
<tr><td><code>Cypro_Minoan</code></td></tr>
<tr><td><code>Cyrillic</code></td></tr>
<tr><td><code>Deseret</code></td></tr>
<tr><td><code>Devanagari</code></td></tr>
<tr><td><code>Dives_Akuru</code></td></tr>
<tr><td><code>Dogra</code></td></tr>
<tr><td><code>Duployan</code></td></tr>
<tr><td><code>Egyptian_Hieroglyphs</code></td></tr>
<tr><td><code>Elbasan</code></td></tr>
<tr><td><code>Elymaic</code></td></tr>
<tr><td><code>Ethiopic</code></td></tr>
<tr><td><code>Georgian</code></td></tr>
<tr><td><code>Glagolitic</code></td></tr>
<tr><td><code>Gothic</code></td></tr>
<tr><td><code>Grantha</code></td></tr>
<tr><td><code>Greek</code></td></tr>
<tr><td><code>Gujarati</code></td></tr>
<tr><td><code>Gunjala_Gondi</code></td></tr>
<tr><td><code>Gurmukhi</code></td></tr>
<tr><td><code>Han</code></td></tr>
<tr><td><code>Hangul</code></td></tr>
<tr><td><code>Hanifi_Rohingya</code></td></tr>
<tr><td><code>Hanunoo</code></td></tr>
<tr><td><code>Hatran</code></td></tr>
<tr><td><code>Hebrew</code></td></tr>
<tr><td><code>Hiragana</code></td></tr>
<tr><td><code>Imperial_Aramaic</code></td></tr>
<tr><td><code>Inherited</code></td></tr>
<tr><td><code>Inscriptional_Pahlavi</code></td></tr>
<tr><td><code>Inscriptional_Parthian</code></td></tr>
<tr><td><code>Javanese</code></td></tr>
<tr><td><code>Kaithi</code></td></tr>
<tr><td><code>Kannada</code></td></tr>
<tr><td><code>Katakana</code></td></tr>
<tr><td><code>Kawi</code></td></tr>
<tr><td><code>Kayah_Li</code></td></tr>
<tr><td><code>Kharoshthi</code></td></tr>
<tr><td><code>Khitan_Small_Script</code></td></tr>
<tr><td><code>Khmer</code></td></tr>
<tr><td><code>Khojki</code></td></tr>
<tr><td><code>Khudawadi</code></td></tr>
<tr><td><code>Lao</code></td></tr>
<tr><td><code>Latin</code></td></tr>
<tr><td><code>Lepcha</code></td></tr>
<tr><td><code>Limbu</code></td></tr>
<tr><td><code>Linear_A</code></td></tr>
<tr><td><code>Linear_B</code></td></tr>
<tr><td><code>Lisu</code></td></tr>
<tr><td><code>Lycian</code></td></tr>
<tr><td><code>Lydian</code></td></tr>
<tr><td><code>Mahajani</code></td></tr>
<tr><td><code>Makasar</code></td></tr>
<tr><td><code>Malayalam</code></td></tr>
<tr><td><code>Mandaic</code></td></tr>
<tr><td><code>Manichaean</code></td></tr>
<tr><td><code>Marchen</code></td></tr>
<tr><td><code>Masaram_Gondi</code></td></tr>
<tr><td><code>Medefaidrin</code></td></tr>
<tr><td><code>Meetei_Mayek</code></td></tr>
<tr><td><code>Mende_Kikakui</code></td></tr>
<tr><td><code>Meroitic_Cursive</code></td></tr>
<tr><td><code>Meroitic_Hieroglyphs</code></td></tr>
<tr><td><code>Miao</code></td></tr>
<tr><td><code>Modi</code></td></tr>
<tr><td><code>Mongolian</code></td></tr>
<tr><td><code>Mro</code></td></tr>
<tr><td><code>Multani</code></td></tr>
<tr><td><code>Myanmar</code></td></tr>
<tr><td><code>Nabataean</code></td></tr>
<tr><td><code>Nag_Mundari</code></td></tr>
<tr><td><code>Nandinagari</code></td></tr>
<tr><td><code>New_Tai_Lue</code></td></tr>
<tr><td><code>Newa</code></td></tr>
<tr><td><code>Nko</code></td></tr>
<tr><td><code>Nushu</code></td></tr>
<tr><td><code>Nyiakeng_Puachue_Hmong</code></td></tr>
<tr><td><code>Ogham</code></td></tr>
<tr><td><code>Ol_Chiki</code></td></tr>
<tr><td><code>Old_Hungarian</code></td></tr>
<tr><td><code>Old_Italic</code></td></tr>
<tr><td><code>Old_North_Arabian</code></td></tr>
<tr><td><code>Old_Permic</code></td></tr>
<tr><td><code>Old_Persian</code></td></tr>
<tr><td><code>Old_Sogdian</code></td></tr>
<tr><td><code>Old_South_Arabian</code></td></tr>
<tr><td><code>Old_Turkic</code></td></tr>
<tr><td><code>Old_Uyghur</code></td></tr>
<tr><td><code>Oriya</code></td></tr>
<tr><td><code>Osage</code></td></tr>
<tr><td><code>Osmanya</code></td></tr>
<tr><td><code>Pahawh_Hmong</code></td></tr>
<tr><td><code>Palmyrene</code></td></tr>
<tr><td><code>Pau_Cin_Hau</code></td></tr>
<tr><td><code>Phags_Pa</code></td></tr>
<tr><td><code>Phoenician</code></td></tr>
<tr><td><code>Psalter_Pahlavi</code></td></tr>
<tr><td><code>Rejang</code></td></tr>
<tr><td><code>Runic</code></td></tr>
<tr><td><code>Samaritan</code></td></tr>
<tr><td><code>Saurashtra</code></td></tr>
<tr><td><code>Sharada</code></td></tr>
<tr><td><code>Shavian</code></td></tr>
<tr><td><code>Siddham</code></td></tr>
<tr><td><code>SignWriting</code></td></tr>
<tr><td><code>Sinhala</code></td></tr>
<tr><td><code>Sogdian</code></td></tr>
<tr><td><code>Sora_Sompeng</code></td></tr>
<tr><td><code>Soyombo</code></td></tr>
<tr><td><code>Sundanese</code></td></tr>
<tr><td><code>Syloti_Nagri</code></td></tr>
<tr><td><code>Syriac</code></td></tr>
<tr><td><code>Tagalog</code></td></tr>
<tr><td><code>Tagbanwa</code></td></tr>
<tr><td><code>Tai_Le</code></td></tr>
<tr><td><code>Tai_Tham</code></td></tr>
<tr><td><code>Tai_Viet</code></td></tr>
<tr><td><code>Takri</code></td></tr>
<tr><td><code>Tamil</code></td></tr>
<tr><td><code>Tangsa</code></td></tr>
<tr><td><code>Tangut</code></td></tr>
<tr><td><code>Telugu</code></td></tr>
<tr><td><code>Thaana</code></td></tr>
<tr><td><code>Thai</code></td></tr>
<tr><td><code>Tibetan</code></td></tr>
<tr><td><code>Tifinagh</code></td></tr>
<tr><td><code>Tirhuta</code></td></tr>
<tr><td><code>Toto</code></td></tr>
<tr><td><code>Ugaritic</code></td></tr>
<tr><td><code>Vai</code></td></tr>
<tr><td><code>Vithkuqi</code></td></tr>
<tr><td><code>Wancho</code></td></tr>
<tr><td><code>Warang_Citi</code></td></tr>
<tr><td><code>Yezidi</code></td></tr>
<tr><td><code>Yi</code></td></tr>
<tr><td><code>Zanabazar_Square</code></td></tr>
</table>

|       | Vim character classes                                                      |
|-------|----------------------------------------------------------------------------|
| `\i`  | identifier character *(NOT SUPPORTED)* *VIM*                               |
| `\I`  | `\i` except digits *(NOT SUPPORTED)* *VIM*                                 |
| `\k`  | keyword character *(NOT SUPPORTED)* *VIM*                                  |
| `\K`  | `\k` except digits *(NOT SUPPORTED)* *VIM*                                 |
| `\f`  | file name character *(NOT SUPPORTED)* *VIM*                                |
| `\F`  | `\f` except digits *(NOT SUPPORTED)* *VIM*                                 |
| `\p`  | printable character *(NOT SUPPORTED)* *VIM*                                |
| `\P`  | `\p` except digits *(NOT SUPPORTED)* *VIM*                                 |
| `\s`  | whitespace character (≡ `[ \t]`) *(NOT SUPPORTED)* *VIM*                   |
| `\S`  | non-white space character (≡ `[^ \t]`) *(NOT SUPPORTED)* *VIM*             |
| `\d`  | digits (≡ `[0-9]`) *VIM*                                                   |
| `\D`  | not `\d` *VIM*                                                             |
| `\x`  | hex digits (≡ `[0-9A-Fa-f]`) *(NOT SUPPORTED)* *VIM*                       |
| `\X`  | not `\x` *(NOT SUPPORTED)* *VIM*                                           |
| `\o`  | octal digits (≡ `[0-7]`) *(NOT SUPPORTED)* *VIM*                           |
| `\O`  | not `\o` *(NOT SUPPORTED)* *VIM*                                           |
| `\w`  | word character *VIM*                                                       |
| `\W`  | not `\w` *VIM*                                                             |
| `\h`  | head of word character *(NOT SUPPORTED)* *VIM*                             |
| `\H`  | not `\h` *(NOT SUPPORTED)* *VIM*                                           |
| `\a`  | alphabetic *(NOT SUPPORTED)* *VIM*                                         |
| `\A`  | not `\a` *(NOT SUPPORTED)* *VIM*                                           |
| `\l`  | lowercase *(NOT SUPPORTED)* *VIM*                                          |
| `\L`  | not lowercase *(NOT SUPPORTED)* *VIM*                                      |
| `\u`  | uppercase *(NOT SUPPORTED)* *VIM*                                          |
| `\U`  | not uppercase *(NOT SUPPORTED)* *VIM*                                      |
| `\_x` | `\x` plus newline, for any `x` *(NOT SUPPORTED)* *VIM*                     |
| `\c`  | ignore case *(NOT SUPPORTED)* *VIM*                                        |
| `\C`  | match case *(NOT SUPPORTED)* *VIM*                                         |
| `\m`  | magic *(NOT SUPPORTED)* *VIM*                                              |
| `\M`  | nomagic *(NOT SUPPORTED)* *VIM*                                            |
| `\v`  | verymagic *(NOT SUPPORTED)* *VIM*                                          |
| `\V`  | verynomagic *(NOT SUPPORTED)* *VIM*                                        |
| `\Z`  | ignore differences in Unicode combining characters *(NOT SUPPORTED)* *VIM* |


|                       | Magic                                                          |
|-----------------------|----------------------------------------------------------------|
| `(?{code})`           | arbitrary Perl code *(NOT SUPPORTED)* *PERL*                   |
| `(??{code})`          | postponed arbitrary Perl code *(NOT SUPPORTED)* *PERL*         |
| `(?n)`                | recursive call to regexp capturing group `n` *(NOT SUPPORTED)* |
| `(?+n)`               | recursive call to relative group `+n` *(NOT SUPPORTED)*        |
| `(?-n)`               | recursive call to relative group `-n` *(NOT SUPPORTED)*        |
| `(?C)`                | PCRE callout *(NOT SUPPORTED)* *PCRE*                          |
| `(?R)`                | recursive call to entire regexp (≡ `(?0)`) *(NOT SUPPORTED)*   |
| `(?&name)`            | recursive call to named group *(NOT SUPPORTED)*                |
| `(?P=name)`           | named backreference *(NOT SUPPORTED)*                          |
| `(?P>name)`           | recursive call to named group *(NOT SUPPORTED)*                |
| `(?(cond)true\|false` | conditional branch *(NOT SUPPORTED)                            |                                   
| `(?(cond)true)`       | conditional branch *(NOT SUPPORTED)*                           |
| `(*ACCEPT)`           | make regexps more like Prolog *(NOT SUPPORTED)*                |
| `(*COMMIT)`           | *(NOT SUPPORTED)*                                              |
| `(*F)`                | *(NOT SUPPORTED)*                                              |
| `(*FAIL)`             | *(NOT SUPPORTED)*                                              |
| `(*MARK)`             | *(NOT SUPPORTED)*                                              |
| `(*PRUNE)`            | *(NOT SUPPORTED)*                                              |
| `(*SKIP)`             | *(NOT SUPPORTED)*                                              |
| `(*THEN)`             | *(NOT SUPPORTED)*                                              |
| `(*ANY)`              | set newline convention *(NOT SUPPORTED)*                       |
| `(*ANYCRLF)`          | *(NOT SUPPORTED)*                                              |
| `(*CR)`               | *(NOT SUPPORTED)*                                              |
| `(*CRLF)`             | *(NOT SUPPORTED)*                                              |
| `(*LF)`               | *(NOT SUPPORTED)*                                              |
| `(*BSR_ANYCRLF)`      | set \R convention *(NOT SUPPORTED)* *PCRE*                     |
| `(*BSR_UNICODE)`      | *(NOT SUPPORTED)* *PCRE*                                       |

