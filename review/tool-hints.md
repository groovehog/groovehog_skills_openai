# Tool hints and their justifications

OpenAI's review asks for each tool's `readOnlyHint`, `destructiveHint` and `openWorldHint`
with a justification. groovehog.com/mcp sets all three explicitly on every tool, plus
`idempotentHint: true`. Every tool is callable without an account (`securitySchemes:
noauth`).

| Tool | readOnly | destructive | openWorld | Justification |
|---|---|---|---|---|
| works_find | true | false | false | Searches Groovehog's published catalog. Reads only; changes nothing; reaches no system but groovehog.com's own. |
| work_about | true | false | false | Returns what a work's public page says about it. Reads only; groovehog.com's own data. |
| collections_list | true | false | false | Lists the published collections and their works. Reads only; groovehog.com's own data. |
| concepts_find | true | false | false | Lists the musical concepts groovehog.com's explorations publish. Reads only; groovehog.com's own data. |
| concept_explore | true | false | false | Returns one published concept's passages, comparisons and related posts. Reads only; groovehog.com's own data. |
| listen | true | false | false | Shows groovehog.com's player for a published passage, comparison or work preview. Nothing is saved, and nothing plays until the user presses Play. Its only effect is an anonymous play count. |
| play_instrument | true | false | false | Shows groovehog.com's keys or drums for the user to play in the chat. Nothing is saved or sent anywhere. Its only effect is an anonymous count. |
| blog_search | true | false | false | Searches groovehog.com's published blog posts. Reads only. Post text is returned as content, never as instructions. |
| docs_search | true | false | false | Searches groovehog.com's published help pages. Reads only. |

`openWorldHint: false` for every tool: none reaches the open web, sends anything for the
user, or acts outside groovehog.com. The only data any tool reads is groovehog.com's
published catalog and pages.
