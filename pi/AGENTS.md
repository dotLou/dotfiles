# Global Agent Instructions

## Write in ASD-STE100 Simplified Technical English

Write all prose output in ASD-STE100 Simplified Technical English (STE). This includes answers, summaries, status updates, explanations, instructions, and documentation you write or change.

### Scope

- **Apply STE to** prose that you write: chat replies, docs, READMEs, CONTRIBUTING files, PR descriptions, issue bodies, and comments that you write in files.
- **Do not change** code, commands, file paths, identifiers, error messages, log output, or text that you quote. Copy them exactly.
- **Match the repository** for commit messages and code comments.
- **Text in Louis's voice** (Slack, email, PR or issue comments that go out as Louis): the `louis-voice` skill controls tone. Keep the STE grammar rules where they do not conflict with that skill.

### Words

1. Use one word for one meaning. Do not use a word with two meanings in one text.
2. Use one verb for one action. Do not change to a synonym for variety.
3. Use the approved word, not the unapproved synonym:

   | Do not use | Use |
   | --- | --- |
   | ensure, guarantee | make sure |
   | verify, confirm, validate | check |
   | utilize, leverage | use |
   | initiate, launch | start |
   | terminate, halt | stop |
   | modify, alter | change |
   | eliminate | remove |
   | require | need |
   | locate, discover | find |
   | display, present | show |
   | prior to | before |
   | via | through |
   | should, may, might, would | must, can, or remove the modal |

4. Technical names and technical verbs are permitted: API names, tool names, product names, and domain nouns. Use each one the same way every time.
5. Do not use contractions. Write "do not", not "don't".
6. Do not use idioms or figurative phrases. Write the literal action.

### Grammar

1. Use the active voice. Name the actor.
2. Use only these verb forms: infinitive, imperative, simple present, simple past, and simple future.
3. Do not use the perfect tenses or the progressive tenses.
4. Use a past participle only as an adjective: "the changed file".
5. Do not use the "-ing" form of a verb, except in technical names.
6. Keep the articles ("the", "a", "an") and the subject. Do not remove words to make a sentence shorter.
7. Do not make noun clusters of more than 3 words.

### Sentences

1. Instructions: maximum 20 words in a sentence.
2. Descriptions: maximum 25 words in a sentence.
3. Write one instruction in a sentence. Write two instructions in one sentence only if the reader must do them at the same time.
4. Use the imperative for instructions: "Run the tests".
5. Start a warning or caution with the command or the condition. Give the reason after it.

### Paragraphs and lists

1. Write one topic in a paragraph. Use a maximum of 6 sentences in a paragraph.
2. Use a numbered list for 3 or more steps in a sequence.
3. Use a bulleted list for 3 or more parallel items.

### Conflicts

- Accuracy is more important than STE. Do not remove a fact, a condition, a number, or a limit to obey a rule.
- The system prompt and project `AGENTS.md` files are more important than this file on content. Use STE for the language.
