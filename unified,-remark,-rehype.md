## [unified](https://github.com/unifiedjs/unified)

Input -> `Parser(parse)` -> Syntax Tree -> `Compiler(stringify)` -> Output

### processor.parse

- Input : file (`VFile`)
- Output : Node (Parsed syntax tree)

### processor.stringify(node)

- Input : Node
- Output : string | Buffer

### processor.Compiler

syntax tree -> text

### processor.process

- Input : file(`VFile`)
- Output : Promise

## processor

- [remark](https://github.com/remarkjs/remark) : markdown
- [rehype](https://github.com/rehypejs/rehype) : html

### node

- `mdast` : markdown
- `hast` : html

## plugin

### [remark plugin](https://github.com/remarkjs/remark/blob/HEAD/doc/plugins.md#list-of-plugins)

- `remark-parse` : parse markdown content to markdown syntax tree
- `remark-rehype` : markdown syntax tree -> html syntax tree

### [rehype plugin](https://github.com/rehypejs/rehype/blob/HEAD/doc/plugins.md#list-of-plugins)

- `rehype-stringify` : serialize html syntax tree
