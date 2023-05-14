## Welcome to the CG-SQL Author's Cut

This is a continuation of the CG/SQL project in OSS form.  Not long after the 11/2022 Meta layoffs the management team decided that it would no longer publish updates to the OSS fork of CG/SQL so the internal version of the system has diverged somewhat.  I can only assume this was a thoughtful decision, but it left the OSS project literally disconnected and with no maintainer.  So, I've created this "Author's Cut" fork which I will maintain as long as I'm able.

Unfortunately, the old cgsql.dev website and the docs there are not something I can transfer/maintain so I've had to retrofit the documentation to be hosted totally under github.  This isn't so bad, but the URLs are somewhat less friendly.  I've also reverted to the original model of using the composed document as the primary way to consume the documents rather than the individual chapters.  The composed document isn't much more than `cat ch*.md x*.md` for the main [Guide ](../blob/main/CQL_Guide/generated/guide.md) and `cat int*.md` for the [Internals](../blob/main/CQL_Guide/generated/internal.md) document. There are also HTML versions of the 
[Guide](https://ricomariani.github.io/CG-SQL-author/CQL_Guide/generated/guide.html) and 
[Internals](https://ricomariani.github.io/CG-SQL-author/CQL_Guide/generated/internal.html) 
available, which can be printed into .pdf to get something like books.

Some of the blogs I wrote had useful documentation as well so I will port those as well, I think the wiki is a good form for those.  I indent to keep writing in blog form for any new things that roll out but since this is no longer my full-time job, I expect that new features will arrive rather slowly.  The most important thing I'd like to do is ensure that there is good coverage of the SQLite language as it evolves.  I'm happy to review and accept pull requests as well.


