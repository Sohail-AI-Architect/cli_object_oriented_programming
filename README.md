# Object-oriented TypeScript CLI

Follow a terminal conversation to see how classes hold state.

[![CI](https://github.com/Sohail-AI-Architect/cli_object_oriented_programming/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/cli_object_oriented_programming/actions/workflows/ci.yml) ![TypeScript](https://img.shields.io/badge/TypeScript-155e75?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-374151?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-166534)

[Check runs](https://github.com/Sohail-AI-Architect/cli_object_oriented_programming/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/cli_object_oriented_programming/issues)

## How it works

Inquirer collects answers and the class methods determine what the program prints.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/cli_object_oriented_programming.git
cd cli_object_oriented_programming
npm ci --ignore-scripts
node index.js
~~~

Change one answer on a second run to compare the output.

No environment keys are required for this example.

## Verify changes

~~~sh
npm ci --ignore-scripts
node --check index.js
~~~

## Attribution

The package credits Syeda Shanzay as the author.
