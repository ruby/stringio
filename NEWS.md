# News

## 3.2.3 - 2026-12-17

### Fixes

  * Fixed a test that breaks other tests that redefine `Warning#warn`
    by leaving `Warning.warn` as a singleton method.
    * GH-282
    * Patch by Nobuyoshi Nakada

### Thanks

  * Nobuyoshi Nakada

## 3.2.2 - 2026-12-16

### Fixes

  * CRuby: Fixed use-after-free when a `Warning.warn` override
    reopens the `StringIO` on a warning for modifying a chilled
    string. `StringIO` now raises `IOError` in this case.
    * GH-279
    * Reported by moltenbit
    * Patch by Nobuyoshi Nakada

### Thanks

  * moltenbit

  * Nobuyoshi Nakada

## 3.2.1 - 2026-12-15

### Improvements

  * Improved documents.
    * GH-195
    * GH-196
    * GH-197
    * GH-201
    * GH-203
    * GH-231
    * Patch by Burdette Lamar
    * Patch by Peter Zhu
    * Patch by Hiroshi SHIBATA

  * Added support for `:SET`, `:CUR` and `:END` as `whence` of
    `StringIO#seek` like `IO#seek`.
    * GH-261

  * Changed the order of argument conversions and state checks to
    match `IO`. For example, `StringIO#read` on a closed `StringIO`
    now raises the error of an argument conversion instead of
    `IOError`.
    * `StringIO#gets`, `StringIO#readlines` and `StringIO#each_line`:
      GH-257
    * `StringIO#read` and `StringIO#pread`: GH-265
    * `StringIO#pos=`, `StringIO#seek` and `StringIO#truncate`:
      GH-262, GH-266
    * `StringIO#write`, `StringIO#putc`, `StringIO#print`,
      `StringIO#<<`, `StringIO#syswrite` and
      `StringIO#write_nonblock`: GH-267
    * JRuby: `StringIO#set_encoding`: GH-272

  * `StringIO#each_line` without a block now returns an enumerator
    even for a closed `StringIO` like `IO#each_line`.
    * GH-257

  * `StringIO#each_line` now checks readability for each line. So
    closing the `StringIO` in the block raises `IOError` for the next
    line like `IO#each_line`.
    * GH-258

  * `StringIO#lineno=` and `StringIO#set_encoding` now raise `IOError`
    for a closed `StringIO` like `IO`. `StringIO#lineno=` also raises
    it for a write-only `StringIO`.
    * GH-276

  * Allowed methods that only query the state, such as
    `StringIO#lineno`, `StringIO#pos`, `StringIO#eof?` and
    `StringIO#closed?`, on a frozen `StringIO`. Methods that change
    the state, such as `StringIO#read` and `StringIO#ungetc`, still
    raise `FrozenError`.
    * GH-205
    * GH-268
    * GH-269
    * Patch by Charles Oliver Nutter
    * Patch by Nobuyoshi Nakada

  * `StringIO#getc` now returns the remaining bytes of a truncated
    character at the end of the string together like `IO#getc`.
    * GH-246
    * Patch by yppp

  * Changed paragraph mode (`StringIO#gets("")` and so on) to match
    `IO`.
    * GH-244
    * GH-255
    * Patch by bardrop

  * CRuby: Added support for chilled strings in Ruby 4.1.
    * GH-219
    * Patch by Jean Boussier

  * CRuby: Made freeing `StringIO` thread safe.
    * GH-222
    * GH-223
    * Patch by Jean Boussier
    * Patch by John Hawthorn

  * CRuby: Adopted `rb_len_t`.
    * GH-228
    * GH-229
    * Patch by Nobuyoshi Nakada
    * Patch by Hiroshi SHIBATA

  * JRuby: Used a non-deprecated compiler flag to build.
    * GH-202
    * Patch by Chad Wilson

  * JRuby: Stopped using deprecated APIs and removed ruby-maven from
    the direct dependencies.
    * GH-208
    * GH-211
    * Patch by Charles Oliver Nutter

### Fixes

  * CRuby: Fixed use-after-free when a conversion of an argument, a
    block or loading a transcoder or an encoding reopens the
    `StringIO`. JRuby: Fixed reading or writing the old data in the
    same cases.
    * GH-257
    * GH-258
    * GH-265
    * GH-266
    * GH-267
    * GH-270
    * GH-271
    * GH-272
    * GH-273
    * GH-274
    * GH-275
    * Reported by Zabith
    * Patch by Yusuke Endoh

  * CRuby: Fixed use-after-free of the string of a `StringIO` that
    shares its data with others by `dup`, `clone` or `reopen`.
    * GH-235

  * Fixed a bug that `StringIO#read` and `StringIO#pread` can read
    into the underlying string.
    * GH-213
    * GH-215
    * Patch by Nobuyoshi Nakada

  * CRuby: Fixed out-of-bounds read in `StringIO#gets` with a limit
    inside a truncated character.
    * GH-233
    * Patch by Aristide CORDONNIER

  * Fixed an infinite loop of `StringIO#gets`, `StringIO#readlines`
    and `StringIO#each_line` with `chomp: true` and a separator of two
    or more bytes.
    * GH-218
    * GH-220
    * Reported by Pranjali Thakur
    * Patch by Nobuyoshi Nakada

  * Fixed inconsistent zero-length reads with an output buffer.
    * GH-238
    * Patch by Kazuki Yamaguchi

  * Fixed crashes and errors of a null device `StringIO`
    (`StringIO.new(nil)`) with an encoding or a BOM, and of
    `StringIO#binmode` and iterations of it.
    * GH-240
    * GH-243

  * Fixed a bug that a piece of a string returned by `StringIO#gets`,
    `StringIO#read` and so on is treated as valid even when it starts
    or ends inside a character.
    * GH-248
    * GH-253
    * Patch by John Hawthorn

  * Fixed a bug that a separator matches from the middle of a
    character.
    * GH-249
    * Patch by saddestmartian

  * Fixed a bug that `StringIO#string=` closes the `StringIO` when the
    conversion of the argument fails.
    * GH-260

  * JRuby: Fixed bugs that `StringIO#getc`, `StringIO#each_codepoint`
    and `StringIO#gets` read out of the string around a truncated
    character.
    * GH-226
    * GH-239
    * GH-241
    * Patch by KBS

  * JRuby: Fixed a bug that `StringIO#ungetc` and `StringIO#ungetbyte`
    fill a wrong range with zeros after the end of the string.
    * GH-225
    * Patch by KBS

  * JRuby: Fixed a bug that `StringIO#ungetc` and
    `StringIO#ungetbyte` don't clear the code range.
    * GH-251
    * Patch by Sungmin Park

  * JRuby: Fixed a bug that `StringIO#each_byte` and
    `StringIO#each_codepoint` don't read data appended in the block.
    * GH-264

  * JRuby: Fixed bugs that `StringIO#pos=` doesn't accept a
    non-`Integer`, `StringIO#readlines` raises
    `NullPointerException` after the end of the string, and mode
    parsing is shared between calls.
    * GH-236
    * GH-242
    * GH-254

### Thanks

  * Burdette Lamar

  * Peter Zhu

  * Hiroshi SHIBATA

  * Charles Oliver Nutter

  * Nobuyoshi Nakada

  * yppp

  * bardrop

  * Jean Boussier

  * John Hawthorn

  * Chad Wilson

  * Zabith

  * Yusuke Endoh

  * Aristide CORDONNIER

  * Kazuki Yamaguchi

  * Pranjali Thakur

  * saddestmartian

  * KBS

  * Sungmin Park

## 3.2.0 - 2025-12-17

### Improvements

  * Improved documents.
    * GH-179
    * GH-188
    * GH-189
    * GH-190
    * GH-191
    * GH-192
    * GH-193
    * GH-194
    * Patch by Burdette Lamar

### Thanks

  * Burdette Lamar

## 3.1.9 - 2025-12-01

### Improvements

  * [DOC] Tweaks for StringIO#each_line
    * GH-165

  * [DOC] Doc for StringIO.size
    * GH-175

  * [DOC] Tweaks for StringIO#fsync
    * GH-173

  * [DOC] Fix #seek link
    * GH-174

  * Add a note about chilled string support to 3.1.8 release note
    * GH-180 fixes GH-179

### Fixes

  * JRuby: Removed use of RubyBasicObject.flags
    * GH-182

### Thanks

  * Burdette Lamar

  * Charles Oliver Nutter

## 3.1.8 - 2025-11-12

### Improvements

  * Improved documents
    * Patch by Burdette Lamar

  * Improved chilled string support
    * GH-128

### Fixes

  * Fixed SEGV in `StringIO#seek` with `SEEK_END` on `StringIO.new(nil)`
    * GH-137
    * Patch by koh-sh

  * Fixed SEGV in `StringIO#read` on `StringIO.new(nil)`

  * Fixed SEGV in `StringIO#pread` on `StringIO.new(nil)`

  * Fixed SEGV in `StringIO#eof?` on `StringIO.new(nil)`

  * JRuby: Fixed a bug that `StringIO#read` doesn't clear code range
    * GH-156
    * Patch by Karol Bucek

### Thanks

  * koh-sh

  * Burdette Lamar

  * Karol Bucek

## 3.1.7 - 2025-04-21

### Improvements

  * CRuby: Added support for `rb_io_mode_t` that will be introduced in
    Ruby 3.5 or later.
    * GH-129
    * Patch by Samuel Williams

### Thanks

  * Samuel Williams

## 3.1.6 - 2025-03-25

### Fixes

  * CRuby: Fix SEGV at unget to a null device StringIO
  * JRuby:
    * Fix NullPointerException at unget to a null device StringIO
    * Use proper checkEncoding signature
    * Update strioWrite logic to match CRuby
    * GH-124

## 3.1.5 - 2025-02-21

### Improvements

  * JRuby: Improved compatibility with CRuby for `StringIO#seek` with
    frozen string.
    * GH-119
    * GH-121

## 3.1.4 - 2025-02-20

### Improvements

  * JRuby: Improved compatibility with CRuby.
    * GH-116

### Fixes

  * CRuby: Fixed a bug that `StringIO` may mutate a shared string.
    * GH-117

## 3.1.3 - 2025-02-14

### Fixes

  * JRuby: Fixed a bug that JRuby may not be able to be started
    * GH-112
    * GH-113
    * Reported by Karol Bucek

### Thanks

  * Karol Bucek

## 3.1.2 - 2024-11-07

### Improvements

  * JRuby: Added support for detecting encoding by BOM.
    * GH-100
    * GH-101

### Fixes

  * CRuby: Fixed a bug that unknown memory may be used by
    `StringIO#ungetc`/`StringIO#ungetbyte`.
    * https://hackerone.com/reports/2805165
    * Reported by manun.

### Thanks

  * manun

## 3.1.1 - 2024-06-13

### Improvements

  * JRuby: Improved.
    * GH-83
    * GH-84
    * GH-85

  * Added `StringIO::MAX_LENGTH`.

  * Added support for NULL `StringIO` by `StringIO.new(nil)`.

  * Improved IO compatibility for partial read.
    * GH-95
    * https://bugs.ruby-lang.org/issues/20418

### Fixes

  * Fixed a bug that coderange isn't updated after overwrite.
    * Reported by Tiago Cardoso.
    * https://bugs.ruby-lang.org/issues/20185
    * GH-77
    * GH-79

### Thanks

  * Tiago Cardoso

## 3.1.0 - 2023-11-28

### Fixes

  * TruffleRuby: Do not compile the C extension

    GH-71

## 3.0.9 - 2023-11-08

### Improvements

  * JRuby: Aligned `StringIO#gets` behavior with the C implementation.

    GH-61

### Fixes

  * CRuby: Fixed `StringIO#pread` with the length 0.

    Patch by Jean byroot Boussier.

    GH-67

  * CRuby: Fixed a bug that `StringIO#gets` with non ASCII compatible
    encoding such as UTF-16 doesn't detect correct new line characters.

    Reported by IWAMOTO Kouichi.

    GH-68

### Thanks

  * Jean byroot Boussier

  * IWAMOTO Kouichi

## 3.0.8 - 2023-08-10

### Improvements

  * Added `StringIO#pread`.

    Patch by Jean byroot Boussier.

    GH-56

  * JRuby: Added `StringIO::VERSION`.

    GH-57 GH-59

### Thanks

  * Jean byroot Boussier

## 3.0.7 - 2023-06-02

  * CRuby: Avoid direct struct usage. This change is for supporting
    Ruby 3.3.

    GH-54

## 3.0.6 - 2023-04-14

### Improvements

  * CRuby: Added support for write barrier.

  * JRuby: Added missing arty-checking.

    GH-48

  * JRuby: Added support for `StringIO.new(encoding:)`.

    GH-45

## 3.0.5 - 2023-02-02

### Improvements

### Fixes

  * Fixed a bug that `StringIO#gets("2+ character", chomp: true)` did not
    remove the separator at the end.
    [[Bug #19389](https://bugs.ruby-lang.org/issues/19389)]

## 3.0.4 - 2022-12-09

### Improvements

  * JRuby: Changed to use flag registry.
    [[GitHub#33](https://github.com/ruby/stringio/pull/26)]

## 3.0.3 - 2022-12-08

### Improvements

  * Improved documents.
    [[GitHub#33](https://github.com/ruby/stringio/pull/33)]
    [[GitHub#34](https://github.com/ruby/stringio/pull/34)]
    [[GitHub#35](https://github.com/ruby/stringio/pull/35)]
    [[GitHub#36](https://github.com/ruby/stringio/pull/36)]
    [[GitHub#37](https://github.com/ruby/stringio/pull/37)]
    [Patch by Burdette Lamar]

### Fixes

  * Fixed a bug that large `StringIO#ungetc`/`StringIO#ungetbyte`
    break internal buffer.

  * Fixed a bug that `StringIO#each("2+ character", chomp: true)` cause
    infinite loop.
    [[Bug #18769](https://bugs.ruby-lang.org/issues/18769)]

  * Fixed a bug that `StringIO#each(nil, chomp: true)` chomps.
    [[Bug #18770](https://bugs.ruby-lang.org/issues/18770)]

  * Fixed a bug that `StringIO#each("", chomp: true)` isn't compatible
    with `IO#each("", chomp: true)`.
    [[Bug #18768](https://bugs.ruby-lang.org/issues/18768)]

  * Fixed a bug that `StringIO#set_encoding` doesn't accept external
    and internal encodings pairo.
    [[GitHub#16](https://github.com/ruby/stringio/issues/16)]
    [Reported by Kenta Murata]

  * Fixed a bug that `StringIO#truncate` isn't compatible with
    `File#truncate`.

### Thanks

  * Kenta Murata

  * Burdette Lamar

