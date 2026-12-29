---
title: Game of Trees moves into OpenBSD base, port removed
link: https://www.undeadly.org/cgi?action=article;sid=20261227194742
source: lobste-rs
published: 2026-12-28T10:19:54Z
updated: 2026-12-28T10:19:54Z
first_seen: 2026-12-29T18:43:10.558313797Z
authors:
- undeadly.org via jbauer
labels:
- openbsd
- vcs
summary: Comments
content: extracted
html: 2026-12-28-game-of-trees-moves-into-openbsd-base-port-removed.html
remote_preview:
  url: https://www.undeadly.org/images/MangaRamblo_25_x.png
  alt: Front page
---

Contributed by [Peter N. M. Hansteen](https://nxdomain.no/~peter/blogposts/) on 2026-12-27 from the it's-in-the-trees!--it's-coming dept.

Ian Darwin (`ian@`) writes in to tell us that

> With this longish [commit](https://mail-archive.com/source-changes@openbsd.org/msg166867.html), Game of Trees moves to base. For those that haven't alrelady been trying out "`got`", there is a handy command cross-reference at [https://gameoftrees.org/comparison.html](https://gameoftrees.org/comparison.html).

The commit [message](https://mail-archive.com/source-changes@openbsd.org/msg166867.html) reads,

> ```
> Date: Sun, 27 Dec 2026 10:41:03 -0600 (CST)
> From: Stefan Sperling 
> To: source-changes@cvs.openbsd.org
> Subject: CVS: cvs.openbsd.org: src
> 
> CVSROOT:        /cvs
> Module name:    src
> Changes by:     stsp@cvs.openbsd.org    2026/12/27 10:41:03
> 
> Log message:
>     Import Game of Trees, a version control system which prioritizes ease
>     of use and simplicity over flexibility: https://gameoftrees.org
> ```

> ```
>     Includes changes relative to got.git for integration into the base system:
>     
>     Set version number to OpenBSD-X.Y, as per uname -r
>     Default to /usr for PREFIX
>     Build all the programs by default, rather than just the client-side ones
>     Fix realinstall targets for 'make release'
>     The test suites were adjusted to keep passing with the programs in base
>     
>     Changes to Game of Trees should now be committed to CVS first.
>     The changes will be synced to the got.git repository at gameoftrees.org 
> where
>     releases will continue, feeding got-portable and gothub.org with updates.
>     
>     The devel/got port and packages will be removed.
>     The UIDs/GIDs of the _gotd, _gotwebd, and _gotsysd user accounts will 
> change.
>     Existing installations will need to be adjusted accordingly.
>     
>     Move into the base system suggested by deraadt@ and robert@.
>     naddy@ and sthen@ helped me with details.
>     
>     Status:
>     
>     Vendor Tag: stsp
>     Release Tags:       stsp_20261227
>     
>     N src/usr.bin/got/LICENCE
>     N src/usr.bin/got/Makefile
>     N src/usr.bin/got/Makefile.inc
>     N src/usr.bin/got/README
>     N src/usr.bin/got/got-version.mk
>     N src/usr.bin/got/TODO
>     N src/usr.bin/got/cvg/Makefile
>     N src/usr.bin/got/cvg/cvg.1
>     N src/usr.bin/got/cvg/cvg.c
>     N src/usr.bin/got/gitwrapper/Makefile
>     N src/usr.bin/got/gitwrapper/gitwrapper.1
>     N src/usr.bin/got/gitwrapper/gitwrapper.c
>     N src/usr.bin/got/got/Makefile
>     N src/usr.bin/got/got/git-repository.5
>     N src/usr.bin/got/got/got-worktree.5
>     N src/usr.bin/got/got/got.1
>     N src/usr.bin/got/got/got.c
>     N src/usr.bin/got/got/got.conf.5
>     N src/usr.bin/got/gotadmin/Makefile
>     N src/usr.bin/got/gotadmin/gotadmin.1
>     N src/usr.bin/got/gotadmin/gotadmin.c
>     N src/usr.bin/got/gotctl/Makefile
>     N src/usr.bin/got/gotctl/gotctl.8
>     N src/usr.bin/got/gotctl/gotctl.c
>     N src/usr.bin/got/gotd/Makefile
>     N src/usr.bin/got/gotd/auth.c
>     N src/usr.bin/got/gotd/auth.h
>     N src/usr.bin/got/gotd/gotd-secrets.conf.5
>     N src/usr.bin/got/gotd/gotd.8
>     N src/usr.bin/got/gotd/gotd.c
>     N src/usr.bin/got/gotd/gotd.conf.5
>     N src/usr.bin/got/gotd/gotd.h
>     N src/usr.bin/got/gotd/imsg.c
>     N src/usr.bin/got/gotd/listen.c
>     N src/usr.bin/got/gotd/listen.h
>     N src/usr.bin/got/gotd/notify.c
>     N src/usr.bin/got/gotd/notify.h
>     N src/usr.bin/got/gotd/parse.y
>     N src/usr.bin/got/gotd/privsep_stub.c
>     N src/usr.bin/got/gotd/repo_imsg.c
>     N src/usr.bin/got/gotd/repo_read.c
>     N src/usr.bin/got/gotd/repo_read.h
>     N src/usr.bin/got/gotd/repo_write.c
>     N src/usr.bin/got/gotd/repo_write.h
>     N src/usr.bin/got/gotd/secrets.c
>     N src/usr.bin/got/gotd/secrets.h
>     N src/usr.bin/got/gotd/session_read.c
>     N src/usr.bin/got/gotd/session_read.h
>     N src/usr.bin/got/gotd/session_write.c
>     N src/usr.bin/got/gotd/session_write.h
>     N src/usr.bin/got/gotd/libexec/Makefile
>     N src/usr.bin/got/gotd/libexec/Makefile.inc
>     N src/usr.bin/got/gotd/libexec/got-notify-email/Makefile
>     N src/usr.bin/got/gotd/libexec/got-notify-email/got-notify-email.c
>     N src/usr.bin/got/gotd/libexec/got-notify-http/Makefile
>     N src/usr.bin/got/gotd/libexec/got-notify-http/got-notify-http.c
>     N src/usr.bin/got/gotd/libexec/gotsys-apply/Makefile
>     N src/usr.bin/got/gotd/libexec/gotsys-apply/gotsys-apply.c
>     N src/usr.bin/got/gotd/libexec/gotsys-check/Makefile
>     N src/usr.bin/got/gotd/libexec/gotsys-check/gotsys-check.c
>     N src/usr.bin/got/gotsh/Makefile
>     N src/usr.bin/got/gotsh/gotsh.1
>     N src/usr.bin/got/gotsh/gotsh.c
>     N src/usr.bin/got/gotsys/Makefile
>     N src/usr.bin/got/gotsys/gotsys.1
>     N src/usr.bin/got/gotsys/gotsys.c
>     N src/usr.bin/got/gotsys/gotsys.conf.5
>     N src/usr.bin/got/gotsys/gotsys.h
>     N src/usr.bin/got/gotsys/parse.y
>     N src/usr.bin/got/gotsys/privsep_stub.c
>     N src/usr.bin/got/gotsysctl/Makefile
>     N src/usr.bin/got/gotsysctl/gotsysctl.8
>     N src/usr.bin/got/gotsysctl/gotsysctl.c
>     N src/usr.bin/got/gotsysd/Makefile
>     N src/usr.bin/got/gotsysd/auth.c
>     N src/usr.bin/got/gotsysd/auth.h
>     N src/usr.bin/got/gotsysd/gotsysd.8
>     N src/usr.bin/got/gotsysd/gotsysd.c
>     N src/usr.bin/got/gotsysd/gotsysd.conf.5
>     N src/usr.bin/got/gotsysd/gotsysd.h
>     N src/usr.bin/got/gotsysd/helpers.c
>     N src/usr.bin/got/gotsysd/helpers.h
>     N src/usr.bin/got/gotsysd/imsg.c
>     N src/usr.bin/got/gotsysd/listen.c
>     N src/usr.bin/got/gotsysd/listen.h
>     N src/usr.bin/got/gotsysd/parse.y
>     N src/usr.bin/got/gotsysd/sysconf.c
>     N src/usr.bin/got/gotsysd/sysconf.h
>     N src/usr.bin/got/gotsysd/libexec/Makefile
>     N src/usr.bin/got/gotsysd/libexec/Makefile.inc
>     N src/usr.bin/got/gotsysd/libexec/gotsys-apply-conf/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-apply-conf/gotsys-apply-conf.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-apply-webconf/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-apply-webconf/gotsys-apply-webconf.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-groupadd/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-groupadd/gotsys-groupadd.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-read-conf/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-read-conf/gotsys-read-conf.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-repo-create/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-repo-create/gotsys-repo-create.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-rmkeys/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-rmkeys/gotsys-rmkeys.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-useradd/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-useradd/gotsys-useradd.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-useradd/pwd_mkdb.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-useradd/pwd_mkdb.h
>     N src/usr.bin/got/gotsysd/libexec/gotsys-userhome/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-userhome/gotsys-userhome.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-userkeys/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-userkeys/gotsys-userkeys.c
>     N src/usr.bin/got/gotsysd/libexec/gotsys-write-conf/Makefile
>     N src/usr.bin/got/gotsysd/libexec/gotsys-write-conf/gotsys-write-conf.c
>     N src/usr.bin/got/gotwebctl/Makefile
>     N src/usr.bin/got/gotwebctl/gotwebctl.8
>     N src/usr.bin/got/gotwebctl/gotwebctl.c
>     N src/usr.bin/got/gotwebd/Makefile
>     N src/usr.bin/got/gotwebd/auth.c
>     N src/usr.bin/got/gotwebd/config.c
>     N src/usr.bin/got/gotwebd/fcgi.c
>     N src/usr.bin/got/gotwebd/got_operations.c
>     N src/usr.bin/got/gotwebd/gotweb.c
>     N src/usr.bin/got/gotwebd/gotwebd.8
>     N src/usr.bin/got/gotwebd/gotwebd.c
>     N src/usr.bin/got/gotwebd/gotwebd.conf.5
>     N src/usr.bin/got/gotwebd/gotwebd.h
>     N src/usr.bin/got/gotwebd/login.c
>     N src/usr.bin/got/gotwebd/pages.tmpl
>     N src/usr.bin/got/gotwebd/parse.y
>     N src/usr.bin/got/gotwebd/sockets.c
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/android-chrome-192x192.png
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/android-chrome-384x384.png
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/apple-touch-icon.png
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/browserconfig.xml
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/favicon-16x16.png
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/favicon-32x32.png
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/favicon.ico
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/got.png
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/got_large.png
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/gotweb.css
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/mstile-150x150.png
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/safari-pinned-tab.svg
>     N src/usr.bin/got/gotwebd/files/htdocs/gotwebd/site.webmanifest
>     N src/usr.bin/got/include/got_blame.h
>     N src/usr.bin/got/include/got_cancel.h
>     N src/usr.bin/got/include/got_commit_graph.h
>     N src/usr.bin/got/include/got_date.h
>     N src/usr.bin/got/include/got_dial.h
>     N src/usr.bin/got/include/got_diff.h
>     N src/usr.bin/got/include/got_error.h
>     N src/usr.bin/got/include/got_fetch.h
>     N src/usr.bin/got/include/got_gotconfig.h
>     N src/usr.bin/got/include/got_keyword.h
>     N src/usr.bin/got/include/got_object.h
>     N src/usr.bin/got/include/got_opentemp.h
>     N src/usr.bin/got/include/got_patch.h
>     N src/usr.bin/got/include/got_path.h
>     N src/usr.bin/got/include/got_privsep.h
>     N src/usr.bin/got/include/got_reference.h
>     N src/usr.bin/got/include/got_repository.h
>     N src/usr.bin/got/include/got_repository_admin.h
>     N src/usr.bin/got/include/got_repository_dump.h
>     N src/usr.bin/got/include/got_repository_load.h
>     N src/usr.bin/got/include/got_send.h
>     N src/usr.bin/got/include/got_serve.h
>     N src/usr.bin/got/include/got_sigs.h
>     N src/usr.bin/got/include/got_utf8.h
>     N src/usr.bin/got/include/got_version.h
>     N src/usr.bin/got/include/got_worktree.h
>     N src/usr.bin/got/include/got_worktree_cvg.h
>     N src/usr.bin/got/lib/Makefile
>     N src/usr.bin/got/lib/arraylist.h
>     N src/usr.bin/got/lib/blame.c
>     N src/usr.bin/got/lib/bloom.c
>     N src/usr.bin/got/lib/bloom.h
>     N src/usr.bin/got/lib/buf.c
>     N src/usr.bin/got/lib/buf.h
>     N src/usr.bin/got/lib/bufio.c
>     N src/usr.bin/got/lib/bufio.h
>     N src/usr.bin/got/lib/commit_graph.c
>     N src/usr.bin/got/lib/date.c
>     N src/usr.bin/got/lib/deflate.c
>     N src/usr.bin/got/lib/delta.c
>     N src/usr.bin/got/lib/delta_cache.c
>     N src/usr.bin/got/lib/deltify.c
>     N src/usr.bin/got/lib/dial.c
>     N src/usr.bin/got/lib/diff.c
>     N src/usr.bin/got/lib/diff3.c
>     N src/usr.bin/got/lib/diff_atomize_text.c
>     N src/usr.bin/got/lib/diff_debug.h
>     N src/usr.bin/got/lib/diff_internal.h
>     N src/usr.bin/got/lib/diff_main.c
>     N src/usr.bin/got/lib/diff_main.h
>     N src/usr.bin/got/lib/diff_myers.c
>     N src/usr.bin/got/lib/diff_output.c
>     N src/usr.bin/got/lib/diff_output.h
>     N src/usr.bin/got/lib/diff_output_edscript.c
>     N src/usr.bin/got/lib/diff_output_plain.c
>     N src/usr.bin/got/lib/diff_output_unidiff.c
>     N src/usr.bin/got/lib/diff_patience.c
>     N src/usr.bin/got/lib/diffreg.c
>     N src/usr.bin/got/lib/dump.c
>     N src/usr.bin/got/lib/error.c
>     N src/usr.bin/got/lib/fetch.c
>     N src/usr.bin/got/lib/fileindex.c
>     N src/usr.bin/got/lib/gitconfig.c
>     N src/usr.bin/got/lib/gitproto.c
>     N src/usr.bin/got/lib/got_lib_deflate.h
>     N src/usr.bin/got/lib/got_lib_delta.h
>     N src/usr.bin/got/lib/got_lib_delta_cache.h
>     N src/usr.bin/got/lib/got_lib_deltify.h
>     N src/usr.bin/got/lib/got_lib_dial.h
>     N src/usr.bin/got/lib/got_lib_diff.h
>     N src/usr.bin/got/lib/got_lib_fileindex.h
>     N src/usr.bin/got/lib/got_lib_gitconfig.h
>     N src/usr.bin/got/lib/got_lib_gitproto.h
>     N src/usr.bin/got/lib/got_lib_gotconfig.h
>     N src/usr.bin/got/lib/got_lib_hash.h
>     N src/usr.bin/got/lib/got_lib_inflate.h
>     N src/usr.bin/got/lib/got_lib_lockfile.h
>     N src/usr.bin/got/lib/got_lib_object.h
>     N src/usr.bin/got/lib/got_lib_object_cache.h
>     N src/usr.bin/got/lib/got_lib_object_create.h
>     N src/usr.bin/got/lib/got_lib_object_idcache.h
>     N src/usr.bin/got/lib/got_lib_object_idset.h
>     N src/usr.bin/got/lib/got_lib_object_parse.h
>     N src/usr.bin/got/lib/got_lib_object_qid.h
>     N src/usr.bin/got/lib/got_lib_pack.h
>     N src/usr.bin/got/lib/got_lib_pack_create.h
>     N src/usr.bin/got/lib/got_lib_pack_index.h
>     N src/usr.bin/got/lib/got_lib_pkt.h
>     N src/usr.bin/got/lib/got_lib_poll.h
>     N src/usr.bin/got/lib/got_lib_privsep.h
>     N src/usr.bin/got/lib/hash.c
>     N src/usr.bin/got/lib/got_lib_ratelimit.h
>     N src/usr.bin/got/lib/got_lib_repository.h
>     N src/usr.bin/got/lib/got_lib_worktree.h
>     N src/usr.bin/got/lib/got_lib_worktree_cvg.h
>     N src/usr.bin/got/lib/gotconfig.c
>     N src/usr.bin/got/lib/gotd_imsg.c
>     N src/usr.bin/got/lib/gotsys_conf.c
>     N src/usr.bin/got/lib/gotsys_imsg.c
>     N src/usr.bin/got/lib/gotsys_uidset.c
>     N src/usr.bin/got/lib/inflate.c
>     N src/usr.bin/got/lib/keyword.c
>     N src/usr.bin/got/lib/load.c
>     N src/usr.bin/got/lib/lockfile.c
>     N src/usr.bin/got/lib/log.c
>     N src/usr.bin/got/lib/log.h
>     N src/usr.bin/got/lib/media.c
>     N src/usr.bin/got/lib/media.h
>     N src/usr.bin/got/lib/murmurhash2.c
>     N src/usr.bin/got/lib/murmurhash2.h
>     N src/usr.bin/got/lib/object.c
>     N src/usr.bin/got/lib/object_cache.c
>     N src/usr.bin/got/lib/object_create.c
>     N src/usr.bin/got/lib/object_idset.c
>     N src/usr.bin/got/lib/object_open_io.c
>     N src/usr.bin/got/lib/object_open_privsep.c
>     N src/usr.bin/got/lib/object_parse.c
>     N src/usr.bin/got/lib/object_qid.c
>     N src/usr.bin/got/lib/opentemp.c
>     N src/usr.bin/got/lib/pack.c
>     N src/usr.bin/got/lib/pack_create.c
>     N src/usr.bin/got/lib/pack_create_io.c
>     N src/usr.bin/got/lib/pack_create_privsep.c
>     N src/usr.bin/got/lib/pack_index.c
>     N src/usr.bin/got/lib/patch.c
>     N src/usr.bin/got/lib/path.c
>     N src/usr.bin/got/lib/pkt.c
>     N src/usr.bin/got/lib/pollfd.c
>     N src/usr.bin/got/lib/privsep.c
>     N src/usr.bin/got/lib/ratelimit.c
>     N src/usr.bin/got/lib/rcsutil.c
>     N src/usr.bin/got/lib/rcsutil.h
>     N src/usr.bin/got/lib/read_gitconfig.c
>     N src/usr.bin/got/lib/read_gitconfig_privsep.c
>     N src/usr.bin/got/lib/read_gotconfig.c
>     N src/usr.bin/got/lib/reference.c
>     N src/usr.bin/got/lib/read_gotconfig_privsep.c
>     N src/usr.bin/got/lib/reference_parse.c
>     N src/usr.bin/got/lib/repository.c
>     N src/usr.bin/got/lib/repository_admin.c
>     N src/usr.bin/got/lib/repository_gitconfig.c
>     N src/usr.bin/got/lib/repository_init.c
>     N src/usr.bin/got/lib/send.c
>     N src/usr.bin/got/lib/serve.c
>     N src/usr.bin/got/lib/sigs.c
>     N src/usr.bin/got/lib/utf8.c
>     N src/usr.bin/got/lib/utf8d.h
>     N src/usr.bin/got/lib/worktree.c
>     N src/usr.bin/got/lib/worktree_cvg.c
>     N src/usr.bin/got/lib/worktree_open.c
>     N src/usr.bin/got/libexec/Makefile
>     N src/usr.bin/got/libexec/Makefile.inc
>     N src/usr.bin/got/libexec/got-fetch-http/Makefile
>     N src/usr.bin/got/libexec/got-fetch-http/got-fetch-http.c
>     N src/usr.bin/got/libexec/got-fetch-pack/Makefile
>     N src/usr.bin/got/libexec/got-fetch-pack/got-fetch-pack.c
>     N src/usr.bin/got/libexec/got-index-pack/Makefile
>     N src/usr.bin/got/libexec/got-index-pack/got-index-pack.c
>     N src/usr.bin/got/libexec/got-read-blob/Makefile
>     N src/usr.bin/got/libexec/got-read-blob/got-read-blob.c
>     N src/usr.bin/got/libexec/got-read-commit/Makefile
>     N src/usr.bin/got/libexec/got-read-commit/got-read-commit.c
>     N src/usr.bin/got/libexec/got-read-gitconfig/Makefile
>     N src/usr.bin/got/libexec/got-read-gitconfig/got-read-gitconfig.c
>     N src/usr.bin/got/libexec/got-read-gotconfig/Makefile
>     N src/usr.bin/got/libexec/got-read-gotconfig/got-read-gotconfig.c
>     N src/usr.bin/got/libexec/got-read-gotconfig/gotconfig.h
>     N src/usr.bin/got/libexec/got-read-gotconfig/parse.y
>     N src/usr.bin/got/libexec/got-read-object/Makefile
>     N src/usr.bin/got/libexec/got-read-object/got-read-object.c
>     N src/usr.bin/got/libexec/got-read-pack/Makefile
>     N src/usr.bin/got/libexec/got-read-pack/got-read-pack.c
>     N src/usr.bin/got/libexec/got-read-patch/Makefile
>     N src/usr.bin/got/libexec/got-read-patch/got-read-patch.c
>     N src/usr.bin/got/libexec/got-read-tag/Makefile
>     N src/usr.bin/got/libexec/got-read-tag/got-read-tag.c
>     N src/usr.bin/got/libexec/got-read-tree/Makefile
>     N src/usr.bin/got/libexec/got-read-tree/got-read-tree.c
>     N src/usr.bin/got/libexec/got-send-pack/Makefile
>     N src/usr.bin/got/libexec/got-send-pack/got-send-pack.c
>     N src/usr.bin/got/regress/Makefile
>     N src/usr.bin/got/regress/Makefile.inc
>     N src/usr.bin/got/regress/cmdline/Makefile
>     N src/usr.bin/got/regress/cmdline/add.sh
>     N src/usr.bin/got/regress/cmdline/backout.sh
>     N src/usr.bin/got/regress/cmdline/blame.sh
>     N src/usr.bin/got/regress/cmdline/branch.sh
>     N src/usr.bin/got/regress/cmdline/cat.sh
>     N src/usr.bin/got/regress/cmdline/checkout.sh
>     N src/usr.bin/got/regress/cmdline/cherrypick.sh
>     N src/usr.bin/got/regress/cmdline/cleanup.sh
>     N src/usr.bin/got/regress/cmdline/clone.sh
>     N src/usr.bin/got/regress/cmdline/commit.sh
>     N src/usr.bin/got/regress/cmdline/common.sh
>     N src/usr.bin/got/regress/cmdline/diff.sh
>     N src/usr.bin/got/regress/cmdline/dump.sh
>     N src/usr.bin/got/regress/cmdline/fetch.sh
>     N src/usr.bin/got/regress/cmdline/histedit.sh
>     N src/usr.bin/got/regress/cmdline/http-server
>     N src/usr.bin/got/regress/cmdline/import.sh
>     N src/usr.bin/got/regress/cmdline/init.sh
>     N src/usr.bin/got/regress/cmdline/integrate.sh
>     N src/usr.bin/got/regress/cmdline/load.sh
>     N src/usr.bin/got/regress/cmdline/log.sh
>     N src/usr.bin/got/regress/cmdline/memleak.sh
>     N src/usr.bin/got/regress/cmdline/merge.sh
>     N src/usr.bin/got/regress/cmdline/pack.sh
>     N src/usr.bin/got/regress/cmdline/patch.sh
>     N src/usr.bin/got/regress/cmdline/rebase.sh
>     N src/usr.bin/got/regress/cmdline/ref.sh
>     N src/usr.bin/got/regress/cmdline/revert.sh
>     N src/usr.bin/got/regress/cmdline/rm.sh
>     N src/usr.bin/got/regress/cmdline/send.sh
>     N src/usr.bin/got/regress/cmdline/stage.sh
>     N src/usr.bin/got/regress/cmdline/status.sh
>     N src/usr.bin/got/regress/cmdline/tag.sh
>     N src/usr.bin/got/regress/cmdline/tree.sh
>     N src/usr.bin/got/regress/cmdline/unstage.sh
>     N src/usr.bin/got/regress/cmdline/update.sh
>     N src/usr.bin/got/regress/cmdline/testdata/bad-tree-entry.bundle
>     N src/usr.bin/got/regress/delta/Makefile
>     N src/usr.bin/got/regress/delta/delta_test.c
>     N src/usr.bin/got/regress/deltify/Makefile
>     N src/usr.bin/got/regress/deltify/deltify_test.c
>     N src/usr.bin/got/regress/fetch/Makefile
>     N src/usr.bin/got/regress/fetch/fetch_test.c
>     N src/usr.bin/got/regress/gotd/.gitignore
>     N src/usr.bin/got/regress/gotd/Makefile
>     N src/usr.bin/got/regress/gotd/README
>     N src/usr.bin/got/regress/gotd/check_test_repo.sh
>     N src/usr.bin/got/regress/gotd/common.sh
>     N src/usr.bin/got/regress/gotd/connection_limit.sh
>     N src/usr.bin/got/regress/gotd/email_notification.sh
>     N src/usr.bin/got/regress/gotd/http-server
>     N src/usr.bin/got/regress/gotd/http_notification.sh
>     N src/usr.bin/got/regress/gotd/http_notification_hmac.sh
>     N src/usr.bin/got/regress/gotd/large_files.sh
>     N src/usr.bin/got/regress/gotd/prepare_large_files.sh
>     N src/usr.bin/got/regress/gotd/prepare_test_repo.sh
>     N src/usr.bin/got/regress/gotd/repo_read.sh
>     N src/usr.bin/got/regress/gotd/repo_read_access_denied.sh
>     N src/usr.bin/got/regress/gotd/repo_write.sh
>     N src/usr.bin/got/regress/gotd/repo_write_empty.sh
>     N src/usr.bin/got/regress/gotd/repo_write_limits.sh
>     N src/usr.bin/got/regress/gotd/repo_write_protected.sh
>     N src/usr.bin/got/regress/gotd/repo_write_readonly.sh
>     N src/usr.bin/got/regress/gotd/request_bad.sh
>     N src/usr.bin/got/regress/gotd/send_bad.sh
>     N src/usr.bin/got/regress/gotd/smtp-server
>     N src/usr.bin/got/regress/gotd/test_git_interop.sh
>     N src/usr.bin/got/regress/gotsysd/.gitignore
>     N src/usr.bin/got/regress/gotsysd/Makefile
>     N src/usr.bin/got/regress/gotsysd/README
>     N src/usr.bin/got/regress/gotsysd/build-got.sh
>     N src/usr.bin/got/regress/gotsysd/common.sh
>     N src/usr.bin/got/regress/gotsysd/http-server
>     N src/usr.bin/got/regress/gotsysd/test_gotsysd.sh
>     N src/usr.bin/got/regress/gotsysd/test_gotwebd.sh
>     N src/usr.bin/got/regress/gotsysd/test_gotwebd_repos_www.sh
>     N src/usr.bin/got/regress/gotsysd/test_gotwebd_www.sh
>     N src/usr.bin/got/regress/gotwebd/Makefile
>     N src/usr.bin/got/regress/gotwebd/action_blame.html
>     N src/usr.bin/got/regress/gotwebd/action_commits.html
>     N src/usr.bin/got/regress/gotwebd/action_diff.html
>     N src/usr.bin/got/regress/gotwebd/action_patch.html
>     N src/usr.bin/got/regress/gotwebd/action_summary.html
>     N src/usr.bin/got/regress/gotwebd/action_tree.html
>     N src/usr.bin/got/regress/gotwebd/commits_page.html
>     N src/usr.bin/got/regress/gotwebd/common.sh
>     N src/usr.bin/got/regress/gotwebd/gotwebd_test.c
>     N src/usr.bin/got/regress/gotwebd/prepare_test_repo.sh
>     N src/usr.bin/got/regress/gotwebd/test_gotwebd.sh
>     N src/usr.bin/got/regress/gotwebd/test_gotwebd_paginate.sh
>     N src/usr.bin/got/regress/idset/Makefile
>     N src/usr.bin/got/regress/idset/idset_test.c
>     N src/usr.bin/got/regress/path/Makefile
>     N src/usr.bin/got/regress/path/path_test.c
>     N src/usr.bin/got/regress/secrets/.gitignore
>     N src/usr.bin/got/regress/secrets/01.conf
>     N src/usr.bin/got/regress/secrets/01.exp
>     N src/usr.bin/got/regress/secrets/02.conf
>     N src/usr.bin/got/regress/secrets/02.exp
>     N src/usr.bin/got/regress/secrets/03.conf
>     N src/usr.bin/got/regress/secrets/04.conf
>     N src/usr.bin/got/regress/secrets/05.conf
>     N src/usr.bin/got/regress/secrets/Makefile
>     N src/usr.bin/got/regress/secrets/secrets-parser.c
>     N src/usr.bin/got/regress/template/00-empty.tmpl
>     N src/usr.bin/got/regress/template/01-noise-only.tmpl
>     N src/usr.bin/got/regress/template/02-only-verbatim.tmpl
>     N src/usr.bin/got/regress/template/02.expected
>     N src/usr.bin/got/regress/template/03-block.tmpl
>     N src/usr.bin/got/regress/template/03.expected
>     N src/usr.bin/got/regress/template/04-flow.tmpl
>     N src/usr.bin/got/regress/template/04.expected
>     N src/usr.bin/got/regress/template/05-loop.tmpl
>     N src/usr.bin/got/regress/template/05.expected
>     N src/usr.bin/got/regress/template/06-escape.tmpl
>     N src/usr.bin/got/regress/template/06.expected
>     N src/usr.bin/got/regress/template/07-printf.tmpl
>     N src/usr.bin/got/regress/template/07.expected
>     N src/usr.bin/got/regress/template/08-dangling.tmpl
>     N src/usr.bin/got/regress/template/08.expected
>     N src/usr.bin/got/regress/template/Makefile
>     N src/usr.bin/got/regress/template/lists.h
>     N src/usr.bin/got/regress/template/runbase.c
>     N src/usr.bin/got/regress/template/runlist.c
>     N src/usr.bin/got/regress/tog/Makefile
>     N src/usr.bin/got/regress/tog/blame.sh
>     N src/usr.bin/got/regress/tog/common.sh
>     N src/usr.bin/got/regress/tog/diff.sh
>     N src/usr.bin/got/regress/tog/log.sh
>     N src/usr.bin/got/regress/tog/ref.sh
>     N src/usr.bin/got/regress/tog/tree.sh
>     N src/usr.bin/got/template/Makefile
>     N src/usr.bin/got/template/parse.y
>     N src/usr.bin/got/template/template.1
>     N src/usr.bin/got/template/template.7
>     N src/usr.bin/got/template/template.c
>     N src/usr.bin/got/template/tmpl.c
>     N src/usr.bin/got/template/tmpl.h
>     N src/usr.bin/got/tog/Makefile
>     N src/usr.bin/got/tog/tog.1
>     N src/usr.bin/got/tog/tog.c
>     N src/usr.bin/got/util/got-build-regress.sh
>     N src/usr.bin/got/util/uncompress-loose-object.sh
>     
>     No conflicts created by this import
> ```

This was followed up by some additional activity, including such housekeeping as adding the user and group to the default configuration and adding the requisite [rc](https://man.openbsd.org/rc) scripts.

This should be turning up in fresh snapshots on your favorite [OpenBSD](https://www.openbsd.org/) [mirror](https://www.openbsd.org/faq/faq4.html#Download) very soon now.

It is also worth noting that the [OpenBSD](https://www.openbsd.org/) site now has a prominent [GotHub Mirror](https://openbsd.gothub.org/) for fetching the project's source code.
