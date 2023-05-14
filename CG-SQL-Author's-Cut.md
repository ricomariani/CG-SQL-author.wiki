Welcome to the CG-SQL-author wiki!

This is a continuation of the CG/SQL project in OSS form.  Not long after the recent Meta layoffs the management team decided that it would not longer publish updates to the OSS fork so the internal version of the system has diverged somewhat.  I can only assume this was a thoughtful decision, but it left the OSS project literally disconnected and with no maintainer.  So I've created this "Author's Cut" fork which I will maintain as long as I'm able.

Unfortunately, the cgsql.dev website and the docs there are not something I can maintain so I've had to retrofit the documentation to be hosted totally under github.  This isn't so bad but the URLs are somewhat less friendly.  I've also reverted to the original model of using the composed document as the primary rather than the individual chapters.  The composed document isn't much more than `cat ch*.md x*.md` for the main Guide and `cat int*.md` for the Internals document.

Some of the blogs I wrote had useful documentation as well so I will port those as well, I think the wiki is a good form for those.  I indent to keep writing in blog form for any new things that roll out but since this is no longer my full-time job, I expect that new features will arrive rather slowly.  The most important thing I'd like to do is ensure that there is good coverage of the SQLite language as it evolves.  I'm happy to review and accept pull requests as well.

## Getting Started

Please refer to our documentation to start using CG/SQL:

- [Introduction](https://github.com/ricomariani/CG-SQL-author/blob/main/docs/introduction.md)
- [CG/SQL Language Guide](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md)
- [CG/SQL Internals](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/internal.md)
- [Getting Started with CG/SQL](https://github.com/ricomariani/CG-SQL-author/blob/main/docs/getting-started.md)
- [Writing a Hello World Program](https://github.com/ricomariani/CG-SQL-author/blob/main/CQL_Guide/generated/guide.md#getting-started)
- [Playground](https://github.com/ricomariani/CG-SQL-author/blob/main/docs/playground.md)

Grammar Diagrams:

- [Language Railroad Diagrams](https://ricomariani.github.io/CG-SQL-author/diagrams/railroad_diagram.html)
- [JSON Output Diagrams](https://ricomariani.github.io/CG-SQL-author/diagrams/json_output_railroad_diagram.html)

