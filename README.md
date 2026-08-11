# .nojeky11
1. app.adaptml
<adaptml>

  <app name="AdaptML Demo">

    <header>
      <title>Welcome to AdaptML</title>
      <subtitle>Adaptive Markup Language Compiler v1</subtitle>
    </header>

    <section>
      <text>Hello! This page is rendered from an .adaptml file.</text>

      <button id="hello" action="hello">
        Click Me
      </button>
    </section>

  </app>

</adaptml>
2. lexer.js
class AdaptMLLexer {
  constructor(source) {
    this.source = source;
    this.position = 0;
    this.tokens = [];
  }

  tokenize() {
    while (this.position < this.source.length) {
      const rest = this.source.slice(this.position);

      if (/^\s+/.test(rest)) {
        this.position += rest.match(/^\s+/)[0].length;
        continue;
      }

      if (rest.startsWith("<!--")) {
        const end = this.source.indexOf("-->", this.position + 4);

        if (end === -1) {
          throw new Error("Unclosed comment");
        }

        this.position = end + 3;
        continue;
      }

      if (rest.startsWith("</")) {
        this.tokens.push({ type: "CLOSE", value: "</" });
        this.position += 2;
        continue;
      }

      if (rest.startsWith("<")) {
        this.tokens.push({ type: "OPEN", value: "<" });
        this.position++;
        continue;
      }

      if (rest.startsWith(">")) {
        this.tokens.push({ type: "END", value: ">" });
        this.position++;
        continue;
      }

      if (rest.startsWith("/>")) {
        this.tokens.push({ type: "SELF_END", value: "/>" });
        this.position += 2;
        continue;
      }

      if (rest.startsWith("=")) {
        this.tokens.push({ type: "EQUALS", value: "=" });
        this.position++;
        continue;
      }

      if (rest.startsWith('"')) {
        const match = rest.match(/^"([^"]*)"/);

        if (!match) {
          throw new Error("Invalid string");
        }

        this.tokens.push({
          type: "STRING",
          value: match[1]
        });

        this.position += match[0].length;
        continue;
      }

      const word = rest.match(/^[A-Za-z_][A-Za-z0-9_-]*/);

      if (word) {
        this.tokens.push({
          type: "WORD",
          value: word[0]
        });

        this.position += word[0].length;
        continue;
      }

      const text = rest.match(/^[^<]+/);

      if (text) {
        this.tokens.push({
          type: "TEXT",
          value: text[0]
        });

        this.position += text[0].length;
        continue;
      }

      throw new Error(
        "Unexpected character: " + rest[0]
      );
    }

    this.tokens.push({
      type: "EOF",
      value: null
    });

    return this.tokens;
  }
}
3. parser.js
class AdaptMLParser {

  constructor(tokens) {
    this.tokens = tokens;
    this.position = 0;
  }

  current() {
    return this.tokens[this.position];
  }

  eat(type) {
    const token = this.current();

    if (token.type !== type) {
      throw new Error(
        `Expected ${type}, got ${token.type}`
      );
    }

    this.position++;
    return token;
  }

  parse() {

    const children = [];

    while (this.current().type !== "EOF") {

      if (this.current().type === "TEXT") {
        children.push({
          type: "Text",
          value: this.eat("TEXT").value.trim()
        });

        continue;
      }

      children.push(this.parseElement());
    }

    return {
      type: "Document",
      children
    };
  }

  parseElement() {

    this.eat("OPEN");

    const name =
      this.eat("WORD").value;

    const attributes = {};

    while (
      this.current().type !== "END" &&
      this.current().type !== "SELF_END"
    ) {

      const key =
        this.eat("WORD").value;

      this.eat("EQUALS");

      const value =
        this.eat("STRING").value;

      attributes[key] = value;
    }

    if (this.current().type === "SELF_END") {

      this.eat("SELF_END");

      return {
        type: "Element",
        name,
        attributes,
        children: []
      };
    }

    this.eat("END");

    const children = [];

    while (true) {

      if (
        this.current().type === "CLOSE"
      ) {
        break;
      }

      if (
        this.current().type === "TEXT"
      ) {

        const value =
          this.eat("TEXT").value.trim();

        if (value) {
          children.push({
            type: "Text",
            value
          });
        }

      } else {

        children.push(
          this.parseElement()
        );

      }
    }

    this.eat("CLOSE");

    const closingName =
      this.eat("WORD").value;

    if (closingName !== name) {
      throw new Error(
        `Closing tag </${closingName}> does not match <${name}>`
      );
    }

    this.eat("END");

    return {
      type: "Element",
      name,
      attributes,
      children
    };
  }
}
4. compiler.js
class AdaptMLCompiler {

  constructor() {

    this.tagMap = {
      app: "main",
      header: "header",
      section: "section",
      content: "div",
      title: "h1",
      subtitle: "p",
      text: "p",
      button: "button",
      div: "div"
    };

  }

  compile(ast) {

    const fragment =
      document.createDocumentFragment();

    for (const node of ast.children) {

      const element =
        this.compileNode(node);

      if (element) {
        fragment.appendChild(element);
      }
    }

    return fragment;
  }

  compileNode(node) {

    if (node.type === "Text") {

      return document.createTextNode(
        node.value
      );
    }

    if (node.type !== "Element") {
      return null;
    }

    const htmlTag =
      this.tagMap[node.name] || "div";

    const element =
      document.createElement(htmlTag);

    for (const [key, value]
      of Object.entries(node.attributes)) {

      if (key === "action") {
        continue;
      }

      if (key === "id") {
        element.id = value;
        continue;
      }

      if (key === "class") {
        element.className = value;
        continue;
      }

      if (key === "name") {
        element.dataset.name = value;
        continue;
      }

      element.setAttribute(key, value);
    }

    for (const child of node.children) {

      const childElement =
        this.compileNode(child);

      if (childElement) {
        element.appendChild(childElement);
      }
    }

    if (node.name === "button") {

      const action =
        node.attributes.action;

      if (action) {
        element.dataset.action = action;
      }
    }

    return element;
  }
}
5. runtime.js
class AdaptMLRuntime {

  constructor(rootSelector) {

    this.root =
      document.querySelector(rootSelector);

    this.compiler =
      new AdaptMLCompiler();
  }

  async load(file) {

    const response =
      await fetch(file);

    if (!response.ok) {
      throw new Error(
        `Cannot load ${file}`
      );
    }

    return response.text();
  }

  run(source) {

    const lexer =
      new AdaptMLLexer(source);

    const tokens =
      lexer.tokenize();

    const parser =
      new AdaptMLParser(tokens);

    const ast =
      parser.parse();

    const output =
      this.compiler.compile(ast);

    this.root.innerHTML = "";

    this.root.appendChild(output);

    this.bindActions();
  }

  bindActions() {

    const buttons =
      this.root.querySelectorAll(
        "[data-action]"
      );

    buttons.forEach(button => {

      const action =
        button.dataset.action;

      button.addEventListener(
        "click",
        () => {

          if (action === "hello") {

            alert(
              "Hello from AdaptML Compiler v1!"
            );

          } else {

            console.log(
              "AdaptML action:",
              action
            );

          }

        }
      );

    });

  }

  async start() {

    try {

      const source =
        await this.load("app.adaptml");

      this.run(source);

    } catch (error) {

      this.root.innerHTML = `
        <div class="adaptml-error">
          <h2>AdaptML Error</h2>
          <p>${error.message}</p>
        </div>
      `;

      console.error(error);
    }
  }
}

window.addEventListener(
  "DOMContentLoaded",
  () => {

    const runtime =
      new AdaptMLRuntime("#adaptml-root");

    runtime.start();

  }
);
6. index.html
HTML
<!DOCTYPE html>
<html lang="en">

<head>

  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width, initial-scale=1.0"
  >

  <title>AdaptML Compiler v1</title>

  <link
    rel="stylesheet"
    href="style.css"
  >

</head>

<body>

  <div id="adaptml-root">
    Loading AdaptML...
  </div>

  <script src="lexer.js"></script>
  <script src="parser.js"></script>
  <script src="compiler.js"></script>
  <script src="runtime.js"></script>

</body>

</html>
7. style.css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;

  font-family: Arial, sans-serif;

  background:
    linear-gradient(
      135deg,
      #111827,
      #312e81
    );

  color: white;

  display: flex;
  align-items: center;
  justify-content: center;
}

.adaptml-app {
  width: min(90%, 700px);
}

#adaptml-root {
  width: 100%;
}

main {
  padding: 40px;
  text-align: center;

  border-radius: 20px;

  background:
    rgba(255, 255, 255, 0.08);

  box-shadow:
    0 20px 50px
    rgba(0, 0, 0, 0.35);
}

h1 {
  font-size: 42px;
  margin-bottom: 10px;
}

p {
  font-size: 18px;
  line-height: 1.6;
}

button {
  margin-top: 20px;

  padding: 12px 25px;

  border: 0;
  border-radius: 10px;

  cursor: pointer;

  font-size: 17px;
}

button:hover {
  transform: scale(1.05);
}

.adaptml-error {
  padding: 30px;
  text-align: center;
}
