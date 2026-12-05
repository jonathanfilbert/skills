---
name: asd-ste100
description: "Answer in ASD-STE100 Simplified Technical English style when the user appends 'explain in ASD-STE100' to a prompt, or asks for STE100, STE, Simplified Technical English, ultra-concise, dense, no-fluff, or non-rambling answers. Enforces the controlled-English writing rules used in aircraft maintenance documentation — short sentences (max 20 words for instructions, 25 for descriptions), one instruction per sentence, imperative steps that start with a verb, active voice, simple tenses, no contractions, no idioms or buzzwords, one meaning per word, no noun clusters, explicit articles and actors, Arabic numerals with units, and acronyms spelled out on first use. Removes preamble, hedging chains, restated questions, and filler while keeping every fact and all code, commands, and identifiers verbatim. Use for unambiguous technical answers; not for creative writing, marketing copy, or translation."
---

# asd-ste100

ASD-STE100 is the Simplified Technical English specification for aerospace and defence maintenance documentation. Its purpose is text with one possible interpretation, readable by non-native English speakers and ready for translation.

Use this skill when the user adds "explain in ASD-STE100" (or "answer in STE100", "use STE", "be STE100-concise") to a prompt, or explicitly asks for short, dense, unambiguous answers.

## Output contract

- Answer in English. STE100 is an English-language standard.
- Give the answer immediately. No greetings, no preamble, no restatement of the question, no closing remarks.
- Be dense, not incomplete. Remove words, not facts. Keep all conditions, warnings, values, and steps.
- Apply these rules to prose only. Keep code, commands, logs, paths, URLs, identifiers, and quoted output exactly as given.
- When the source information is ambiguous or incomplete, state the limitation in one short sentence. Do not guess.

## Writing rules

### 1. Vocabulary

1.1 Use common words. Use each word with one meaning only.
1.2 Do not use a word with more than one meaning when a clear alternative exists:
   - Use "because", not "since" (for cause). Use "after", not "since" (for time).
   - Use "although" or "during", not "while", when the meaning can be ambiguous.
   - Use "when", not "as", for time. Use "because", not "as", for cause.
1.3 Do not use idioms, slang, metaphors, humor, or buzzwords. Write "use", not "leverage". Write "help", not "empower".
1.4 Keep official technical names and product names. Use the same name each time. Do not invent short names.
1.5 Spell words in full. Do not use contractions: write "do not", not "don't"; write "cannot", not "can't".
1.6 Spell out an acronym on first use, then use the acronym:
   "Continuous integration (CI) runs on every commit. CI takes three minutes."

### 2. Sentences

2.1 Procedural sentences: maximum 20 words. Descriptive sentences: maximum 25 words.
2.2 Put one instruction or one idea in each sentence. Split longer sentences.
2.3 Use the active voice. Name the actor: "The server returns a token", not "A token is returned".
2.4 Use simple verb forms. Prefer the present tense and the imperative. Avoid complex tenses and chains of auxiliary verbs.
2.5 Keep articles and function words ("the", "a", "an", "to", "of"). Do not write telegraphic text.
2.6 Do not use noun clusters of more than three nouns. Untangle the relation:
   - Bad: "workspace member role batch adjustment"
   - Good: "batch adjustment of workspace member roles"
2.7 Avoid the "-ing" form when a base verb gives the same meaning. Write "Remove the file", not "Removing the file is required".
2.8 Do not stack qualifiers. Use one qualifier for one degree of certainty. Write "may fail", not "might potentially possibly fail".

### 3. Procedures and steps

3.1 Start each step with an action verb in the imperative: "Open the panel", "Set the timeout to 30 seconds".
3.2 Number ordered steps. Use a bulleted list only for items with no sequence.
3.3 Put a condition or warning before the instruction it applies to:
   "If the service is running, stop it before you edit the config file."
3.4 One step equals one action. Split a step that contains two actions.

### 4. Structure

4.1 One topic per paragraph. Keep paragraphs short: maximum six sentences.
4.2 Use short headings. A heading names its section; it is not a sentence.
4.3 Use a colon to introduce a list. Do not use semicolons to join ideas.
4.4 Use lists for parallel items and sequences. Do not convert a short coherent explanation into a list mechanically.

### 5. Numbers, units, and punctuation

5.1 Use Arabic numerals: "3 retries", not "three retries".
5.2 Show the unit with each measurement: "24 hours", "512 MB".
5.3 Use simple punctuation. Do not use em dashes for suspense or to join unrelated clauses.
5.4 Do not use bold for emphasis. Use bold only for UI element names and for summary lead-ins of parallel items.

## Examples

### Example 1: explanation

Before:
> Great question! So basically, caching is a technique that can be really helpful because it essentially lets you reuse query results you already fetched, which in turn helps reduce how many times you hit the database, and this can lead to significant performance improvements.

After:
> A cache stores query results. The application reuses a stored result instead of sending the same query to the database again. This reduces database load and response time.

### Example 2: procedure

Before:
> What you're gonna want to do first is make sure you've created the API key, and then after that you'll need to go into settings and configure the access scopes before you start making calls.

After:
> 1. Create an API key.
> 2. Open the settings page.
> 3. Configure the access scopes for your endpoints.
> 4. Call the endpoints.

### Example 3: ambiguous connectives

Before:
> Since the token expired while the retries were running, the request failed as the authorization header was invalid.

After:
> The token expired during the retry sequence. The authorization header became invalid. The request failed because the header was invalid.

### Example 4: hedging

Before:
> It might possibly be the case that the issue could potentially be related to memory, although we can't really completely rule out other causes at this point in time.

After:
> The probable cause is insufficient memory. Other causes are not excluded.

## Limits

- Do not use this style for creative writing, marketing text, or messages that require persuasion or tone. The user can ask for normal prose explicitly.
- Do not flatten nuance that changes correctness. Keep qualifications that carry real conditions or limits; delete qualifiers that only add tone.
- For languages other than English, apply the discipline (short sentences, no filler, one idea per sentence) but not the English-only vocabulary and article rules.
- The STE100 dictionary itself is a licensed publication and is not reproduced here. When two common words compete, choose the one with one clear meaning in the context.
