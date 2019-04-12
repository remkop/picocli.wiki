```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(date 1555057295970)
+++ src/main/java/picocli/CommandLine.java	(date 1555057295970)
@@ -11839,31 +11839,76 @@
                 throw new IllegalStateException(column.overflow.toString());
             }
             private static int length(Text str) {
-                return str.length; // TODO count some characters as double length
+                return length(str, str.from, str.length);
+            }
+            private static int length(Text str, int from, int length) {
+                int result = 0;
+                for (int i = from; i < str.from + length; i++) {
+                    result += isCharCJK(str.plain.charAt(i)) ? 2 : 1;
+                }
+                return result;
             }
 
+            /**
+             * Given a character, is this character considered to be a CJK character?
+             * Shamelessly stolen from
+             * <a href="http://stackoverflow.com/questions/1499804/how-can-i-detect-japanese-text-in-a-java-string">StackOverflow</a>
+             * where it was contributed by user Rakesh N. (Upvote! :-) )
+             * @param c Character to test
+             * @return {@code true} if the character is a CJK character
+             */
+            static boolean isCharCJK(char c) {
+                Character.UnicodeBlock unicodeBlock = Character.UnicodeBlock.of(c);
+                return (unicodeBlock == Character.UnicodeBlock.HIRAGANA)
+                        || (unicodeBlock == Character.UnicodeBlock.KATAKANA)
+                        || (unicodeBlock == Character.UnicodeBlock.KATAKANA_PHONETIC_EXTENSIONS)
+                        || (unicodeBlock == Character.UnicodeBlock.HANGUL_COMPATIBILITY_JAMO)
+                        || (unicodeBlock == Character.UnicodeBlock.HANGUL_JAMO)
+                        || (unicodeBlock == Character.UnicodeBlock.HANGUL_SYLLABLES)
+                        || (unicodeBlock == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS)
+                        || (unicodeBlock == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS_EXTENSION_A)
+                        || (unicodeBlock == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS_EXTENSION_B)
+                        || (unicodeBlock == Character.UnicodeBlock.CJK_COMPATIBILITY_FORMS)
+                        || (unicodeBlock == Character.UnicodeBlock.CJK_COMPATIBILITY_IDEOGRAPHS)
+                        || (unicodeBlock == Character.UnicodeBlock.CJK_RADICALS_SUPPLEMENT)
+                        || (unicodeBlock == Character.UnicodeBlock.CJK_SYMBOLS_AND_PUNCTUATION)
+                        || (unicodeBlock == Character.UnicodeBlock.ENCLOSED_CJK_LETTERS_AND_MONTHS)
+                        //The magic number here is the separating index between full-width and half-width
+                        || (unicodeBlock == Character.UnicodeBlock.HALFWIDTH_AND_FULLWIDTH_FORMS && c < 0xFF61);
+            }
+
+            static class Count {
+                int charCount;
+                int columnCount;
+            }
             private int copy(BreakIterator line, Text text, Text columnValue, int offset) {
                 // Deceive the BreakIterator to ensure no line breaks after '-' character
                 line.setText(text.plainString().replace("-", "\u00ff"));
-                int done = 0;
+                Count count = new Count();
                 for (int start = line.first(), end = line.next(); end != BreakIterator.DONE; start = end, end = line.next()) {
                     Text word = text.substring(start, end); //.replace("\u00ff", "-"); // not needed
-                    if (columnValue.maxLength >= offset + done + length(word)) {
-                        done += copy(word, columnValue, offset + done); // TODO messages length
+                    if (columnValue.maxLength >= offset + count.columnCount + length(word)) {
+                        copy(word, columnValue, offset + count.charCount, count);
                     } else {
                         break;
                     }
                 }
-                if (done == 0 && length(text) + offset > columnValue.maxLength) {
+                if (count.charCount == 0 && length(text) + offset > columnValue.maxLength) {
                     // The value is a single word that is too big to be written to the column. Write as much as we can.
-                    done = copy(text, columnValue, offset);
+                    copy(text, columnValue, offset, count);
                 }
-                return done;
+                return count.charCount;
             }
             private static int copy(Text value, Text destination, int offset) {
+                Count count = new Count();
+                copy(value, destination, offset, count);
+                return count.charCount;
+            }
+            private static void copy(Text value, Text destination, int offset, Count count) {
                 int length = Math.min(value.length, destination.maxLength - offset);
                 value.getStyledChars(value.from, length, destination, offset);
-                return length;
+                count.columnCount += length(value, value.from, length);
+                count.charCount += length;
             }
 
             /** Copies the text representation that we built up from the options into the specified StringBuilder.
```

test

```
    @Test
    public void testCharCJKDoubleWidthText() {
        @Command(name = "cjk", mixinStandardHelpOptions = true, description = {
                "12345678901234567890123456789012345678901234567890123456789012345678901234567890",
                "ANSI\u9713\uff6c\u8375\u7259\uff7a\u4e1e\ufffd\u73b2\u5f0d\u8373\ufffd\u9058\u698a\uff78\uff66\u8700\ufffd\u83eb\uff61\u873f\uff77\u9027\ufffd\u9713\uff6c\u8375\u7259\uff7a\u4e1e\ufffd\u73b2\ufffd\ufffd\u8703\ufffd\ufffd\uff7c\u6a8e\u7551\u83a0\u53d6\u800c\u86fb\uff76\u9697\ufffd\u9b1a\u7b2c\u679a\u8b5b\uff6c\u
6248\u80b2\uff6b\uff6f\u8373\u9854\u566a\u8708\u753b\ufffd\ufffd\u83f4\u54b2\uff7d\uff6e\u7e32\ufffd\u9b1a\u61c6\u7261\u8725\u609f\ufffd\uff76\u8389\u591c\ufffd\u86fe\uff61\uff79\u7e32\u3087\u60e0\u8b41\ufffd\u8b5b\uff6c\u8373\uff6d\u880f\u609f\ufffd\uff65\u9051\uff6e\u87b3\u5902\u566a\u87c4\u82d3\u9c0d\u880e\u4e1e\ufffd\u66a6\
uff7c\u609f\uff64\uff67\u9a5b\uff68\u86fb\ufffd\u8389\uff65ESC\u9713\uff6c\u8375\u7259\uff6d\u793c\uff6c\uff66\u8725\u572d"[\"\u87c4\u793c\uff6c\uff66\u8811\ufffd\u87cb\u5177\uff7c\u6a8e\uff7b\u80b2\uff6b\uff6f\u83a8\u58fd\u6ed1\u9711\u5429\uff7a\u5e1b\uff6d\u82d3\u9c0d\u880e\u4e1e\ufffd\u82d3\uff67\uff63\u9a65\u8d0b\uff78\uff7
a\u9036\uff78\u880e\u76ae\u566a\u8b16\ufffd\u8389\uff64\ufffd\uff7c\u745a\ufffd\u5fa1\uff78\u80b4\u5f0d\u8b4e\uff6e\u9a3e\u5902\u566a\u87c4\u793c\uff6c\uff66\u90db\u4e5f\ufffd\u221a\ufffd\ufffd",
        "ANSI\u880e\u4e1e\ufffd\u73b2\u5f0d\u8768\uff68\u83a0\u609f\u9999\u8373\u4e5f\uff7a\uff6a\u8373\ufffd\u870a\u221d\uff79\uff74\u8389\uff63\u8811\u52df\ufffd\uff65\u9027\ufffd\u8b6c\ufffd\u8703\ufffd\ufffd\uff7c\u6a8e\u7551\u8389\uff65\u873f\u7d0b\uff7b\uff63\u8fda\uff79\u87b3\u58fb\uff7a\u5b88\uff7b\u80b2\uff6b\uff6f\u84
13\u5e1b\uff7a\u6ccc\u819a\u9027\ufffd\u880e\u4e1e\ufffd\u66a6\uff7c\u609f\uff79\uff76\u8768\uff68\u83a0\u609f\u9999\u8373\u4e5f\uff7a\uff6a\u8708\uff6b\u870a\u221d\uff79\uff74\u8389\uff63\u8b4c\uff69\u8b5b\u6eb7\uff7c\ufffd\u87cb\u53e5\u60e0\u96b6\uff61\u9082\u73b2\u60fb\u96b6\uff7e\u879f\ufffd\u87f6\u3087\u60fb\u8373\u96c1\uf
f79\uff7f\u8c55\u5e11\uff7d\uff7f\u9015\uff68\u7e32\u3086\uff78\u53d6\u63a0\u8b5b\u6ebd\uff7c\uff7a\u87c6\u5927\ufffd\u753b\ufffd\ufffd\u9058\uff7b\u8709\uff68\u8709\u6eaf\ufffd\uff7d\u9027\ufffd\u9089\uff7b\u6248\u6ebd\u5d8c\u8c48\u8cbb\uff7c\u68a7\u7720\u9015\u6ebd\u566a\u9015\uff75\u87c4\u4ed9\ufffd\uff6c\u873b\u9811\u6538\u
9089\uff7b\u6248\u6ec9\uff7d\uff7f\u9015\uff68ANSI\u880e\u4e1e\ufffd\u73b2\u96bc\u9711\u5e1b\ufffd\uff76\u8b4f\uff7e\u9049\uff7a\u7e32\u3088\uff6d\uff63\u8b4f\uff6f\u8757\ufffd\u8373\uff7a\u9711\u5429\uff78\uff6a\u8734\u6eb7\u5c4f\ufffd\uff7c\u7a9fNSI\u880e\u4e1e\ufffd\u601c\u5e8f\u8b0c\u8749\uff7a\ufffd\u8b07\ufffd\u8b5b\u7259
\u5b9b\u9a3e\ufffd\u8760\ufffd\u8708\uff71\u8737\u7881\u32a6\u9015\uff68\u9027\ufffd\u8b6c\ufffd\u8703\ufffd\u7e32\ufffd",
        "\u8768\uff6821\u8373\u4e5f\uff7a\uff6a\ufffd\uff7c\u609f\uff70\uff7d\u9082\uff61\u9051\uff6c\u8389\uff76\u8b41\ufffd\u8b5b\uff6c\u6248\u80b2\uff6b\uff6f\u87fe\uff72\u6248\u5270\uff76\u9811\u64c2\u96dc\u96c1\uff70\u53f0\uff7a\ufffd\ufffd\uff7c\u5fa1\uff7d\ufffdANSI\u8b6c\ufffd\u8703\ufffd\u8413\u6649\u252f\u87c4\u4f1c\u
60e0\ufffd\uff7c\u609f\u5c4f\u8373\uff7a\u879f\uff67\u879f\u58fd\u711a\u6248\u80b2\uff6b\uff6f\u8b93\uff61\u8ae1\u6eb7\u52e3\u83a8\u58fc\uff6f\uff79\u9a5b\uff68\u86fb\ufffdANSI\u9713\uff6c\u8375\u7259\uff7a\u4e1e\ufffd\u82d3\uff7f\u5e44\uff61\u745a\uff67\uff63\u9a65\u7feb\ufffd\u3086\uff78\ufffd\u8373\uff6a\u86df\uff7c\u8815\u7
3b2\uff73\uff68\u8ae2\u5197\u566a\u8413\u53e5\uff64\u5301\u5f0d\ufffd\uff7c\u609f\u60e0\u8815\uff6e\u9713\uff6fWindows 10\u8b56\uff74\u8b41\uff70TH2\u8375\u53e5\u71d5\ufffd\uff7c\u4fc2indows\u8b2b\u583a\uff7d\u61c3\uff73\uff7b\u6248\u6ebd\u566aWin32\u8b17\uff67\u86fb\uff76\u873f\uff70\u8b4f\uff6f\u8373\u80b4\u9aea\u8b16\u3001NS
I\u9713\uff6c\u8375\u7259\uff7a\u4e1e\ufffd\u793c\u566a\u7e32\ufffd"})
        class App {
            @Option(names = {"-x", "--long"}, description = "\u8b5b\ufffd\u86fb\u6662\uff7c\u609f\ufffd\u8375\u53d6\uff6f\u4e08\uff78\uff6a\u9697\ufffd\u9b1a\u918d\uff7b\u80b2\uff6b\uff6f\u86fb\uff76\u9a3e\ufffd\u8760\ufffd\u9a5b\uff7d\u8737\ufffd\u95be\uff6a\u8c7a\uff7b\u8709\ufffd\u83a0\ufffd\u8fda\uff79\u87b3\u5902\u566a\u97
13\uff6c\u8375\u7259\uff7a\u4e1e\ufffd\u793c\u7551\u83a0\u53d6\u9d2c\u9666\u5fa1\uff78\ufffd\u83a0\u5e37\u97f3\u8c3f\u9811\u6843\u83f4\u61f6\uff7c\u68a7\uff6f\u6ccc\uff66\u3088\u6ed1\u8708\u753b\ufffd\ufffd\u9102\uff6e\u83a0\u4e3b\uff71\u4e1e\uff79\u7a42\uff78\u9854\u566a\u8b5f\u8749\uff78\uff6a\u83f4\u54b2\uff7d\uff6e\u7e32\u3
086\uff78\uff7e\u8413\u533a\u64c2\u96b8\uff74\ufffd\uff7c\u7941T52\u6248\u80b2\uff6b\uff6f\u8708\u222c\uff6e\uff78\u9a3e\u590a\uff7f\ufffd\u873f\u9df9\ufffd\u30fbSC\u87c4\u793c\uff6c\uff66\u7e32\u3010\u87c4\u793c\uff6c\uff66\ufffd\uff7c\u609f\u9318\u9af1\uff62\u970d\u6ec9\uff78\u8d0b\uff78\uff64\u8373\uff6a\u9072\u6211\uff7a\u6
52f,y\u83f4\u54b2\uff7d\uff6e\u9027\ufffd\u8b28\uff70\u86df\uff7c\u8709\ufffd\u8373\ufffd32\u9027\ufffd\u87c4\u793c\uff6c\uff66\ufffd\uff7c\u90c1\uff7f\u544e\u5f0d\u8373\uff7a\u83a0\ufffd\u8389\u62f6SCII\u9068\uff7a\u8b6c\uff7c\u87c4\u793c\uff6c\uff66\u8811\ufffd\u87cb\u5177\uff7c\u609f\uff79\uff76\u9a55\uff7f\u8811\ufffd\u8b17
\uff67\u86fb\uff76\u87c4\u793c\uff6c\uff66\ufffd\uff7c\u4f1a\uff7c\u609f\uff70\ufffd\u8708\u753b\ufffd\ufffd\u9102\uff6e\u83a0\u4e3b\uff71\u4e1e\uff79\u7a42\uff78\u9854\u566ax,y\u83f4\u54b2\uff7d\uff6e\u7e32\ufffd")
            int x;
        }
        String usageMessage = new CommandLine(new App()).getUsageMessage();
        String expected = String.format("" +
                "Usage: cjk [-hV] [-x=<x>]%n" +
                "12345678901234567890123456789012345678901234567890123456789012345678901234567890%n" +
                "ANSI\u9713\uff6c\u8375\u7259\uff7a\u4e1e\ufffd\u73b2\u5f0d\u8373\ufffd\u9058\u698a\uff78\uff66\u8700\ufffd\u83eb\uff61\u873f\uff77\u9027\ufffd\u9713\uff6c\u8375\u7259\uff7a\u4e1e\ufffd\u73b2\ufffd\ufffd\u8703\ufffd\ufffd\uff7c\u6a8e\u7551\u83a0\u53d6\u800c\u86fb\uff76\u9697\ufffd\u9b1a\u7b2c\u679a\u8b5b\uff6c\u
6248\u80b2\uff6b\uff6f\u8373\u9854\u566a\u8708\u753b\ufffd\ufffd\u83f4\u54b2\uff7d\uff6e\u7e32\ufffd\u9b1a\u61c6\u7261%n" +
                "\u8725\u609f\ufffd\uff76\u8389\u591c\ufffd\u86fe\uff61\uff79\u7e32\u3087\u60e0\u8b41\ufffd\u8b5b\uff6c\u8373\uff6d\u880f\u609f\ufffd\uff65\u9051\uff6e\u87b3\u5902\u566a\u87c4\u82d3\u9c0d\u880e\u4e1e\ufffd\u66a6\uff7c\u609f\uff64\uff67\u9a5b\uff68\u86fb\ufffd\u8389\uff65ESC\u9713\uff6c\u8375\u7259\uff6d\u793c\uf
f6c\uff66\u8725\u572d"[\"\u87c4\u793c\uff6c\uff66\u8811\ufffd\u87cb\u5177\uff7c\u6a8e\uff7b\u80b2\uff6b\uff6f\u83a8\ufffd%n" +
                "\u8b1a\u9858\uff7f\u5429\uff7a\u5e1b\uff6d\u82d3\u9c0d\u880e\u4e1e\ufffd\u82d3\uff67\uff63\u9a65\u8d0b\uff78\uff7a\u9036\uff78\u880e\u76ae\u566a\u8b16\ufffd\u8389\uff64\ufffd\uff7c\u745a\ufffd\u5fa1\uff78\u80b4\u5f0d\u8b4e\uff6e\u9a3e\u5902\u566a\u87c4\u793c\uff6c\uff66\u90db\u4e5f\ufffd\u221a\ufffd\ufffd%n" +
                "ANSI\u880e\u4e1e\ufffd\u73b2\u5f0d\u8768\uff68\u83a0\u609f\u9999\u8373\u4e5f\uff7a\uff6a\u8373\ufffd\u870a\u221d\uff79\uff74\u8389\uff63\u8811\u52df\ufffd\uff65\u9027\ufffd\u8b6c\ufffd\u8703\ufffd\ufffd\uff7c\u6a8e\u7551\u8389\uff65\u873f\u7d0b\uff7b\uff63\u8fda\uff79\u87b3\u58fb\uff7a\u5b88\uff7b\u80b2\uff6b\u
ff6f\u8413\u5e1b\uff7a\u6ccc\u819a\u9027\ufffd\u880e\u4e1e\ufffd\u66a6\uff7c\u609f\uff79\uff76\u8768\uff68\u83a0\u609f\u9999%n" +
                "\u8373\u4e5f\uff7a\uff6a\u8708\uff6b\u870a\u221d\uff79\uff74\u8389\uff63\u8b4c\uff69\u8b5b\u6eb7\uff7c\ufffd\u87cb\u53e5\u60e0\u96b6\uff61\u9082\u73b2\u60fb\u96b6\uff7e\u879f\ufffd\u87f6\u3087\u60fb\u8373\u96c1\uff79\uff7f\u8c55\u5e11\uff7d\uff7f\u9015\uff68\u7e32\u3086\uff78\u53d6\u63a0\u8b5b\u6ebd\uff7c\uff7a
\u87c6\u5927\ufffd\u753b\ufffd\ufffd\u9058\uff7b\u8709\uff68\u8709\u6eaf\ufffd\uff7d\u9027\ufffd\u9089\uff7b\u6248\u6ebd\u5d8c%n" +
                "\u8c48\u8cbb\uff7c\u68a7\u7720\u9015\u6ebd\u566a\u9015\uff75\u87c4\u4ed9\ufffd\uff6c\u873b\u9811\u6538\u9089\uff7b\u6248\u6ec9\uff7d\uff7f\u9015\uff68ANSI\u880e\u4e1e\ufffd\u73b2\u96bc\u9711\u5e1b\ufffd\uff76\u8b4f\uff7e\u9049\uff7a\u7e32\u3088\uff6d\uff63\u8b4f\uff6f\u8757\ufffd\u8373\uff7a\u9711\u5429\uff78\u
ff6a\u8734\u6eb7\u5c4f\ufffd\uff7c\u7a9fNSI\u880e\u4e1e\ufffd\u601c\u5e8f\u8b0c\u8749\uff7a\ufffd%n" +
                "\u8b07\ufffd\u8b5b\u7259\u5b9b\u9a3e\ufffd\u8760\ufffd\u8708\uff71\u8737\u7881\u32a6\u9015\uff68\u9027\ufffd\u8b6c\ufffd\u8703\ufffd\u7e32\ufffd%n" +
                "\u8768\uff6821\u8373\u4e5f\uff7a\uff6a\ufffd\uff7c\u609f\uff70\uff7d\u9082\uff61\u9051\uff6c\u8389\uff76\u8b41\ufffd\u8b5b\uff6c\u6248\u80b2\uff6b\uff6f\u87fe\uff72\u6248\u5270\uff76\u9811\u64c2\u96dc\u96c1\uff70\u53f0\uff7a\ufffd\ufffd\uff7c\u5fa1\uff7d\ufffdANSI\u8b6c\ufffd\u8703\ufffd\u8413\u6649\u252f\u87c4
\u4f1c\u60e0\ufffd\uff7c\u609f\u5c4f\u8373\uff7a\u879f\uff67\u879f\u58fd\u711a\u6248\u80b2\uff6b\uff6f\u8b93\uff61\u8ae1\ufffd%n" +
                "\u874e\uff68\u83a8\u58fc\uff6f\uff79\u9a5b\uff68\u86fb\ufffdANSI\u9713\uff6c\u8375\u7259\uff7a\u4e1e\ufffd\u82d3\uff7f\u5e44\uff61\u745a\uff67\uff63\u9a65\u7feb\ufffd\u3086\uff78\ufffd\u8373\uff6a\u86df\uff7c\u8815\u73b2\uff73\uff68\u8ae2\u5197\u566a\u8413\u53e5\uff64\u5301\u5f0d\ufffd\uff7c\u609f\u60e0\u8815\u
ff6e\u9713\uff6fWindows 10\u8b56\uff74\u8b41\uff70TH2\u8375\ufffd%n" +
                "\u8711\u643e\uff7c\u4fc2indows\u8b2b\u583a\uff7d\u61c3\uff73\uff7b\u6248\u6ebd\u566aWin32\u8b17\uff67\u86fb\uff76\u873f\uff70\u8b4f\uff6f\u8373\u80b4\u9aea\u8b16\u3001NSI\u9713\uff6c\u8375\u7259\uff7a\u4e1e\ufffd\u793c\u566a\u7e32\ufffd%n" +
                "  -h, --help       Show this help message and exit.%n" +
                "  -V, --version    Print version information and exit.%n" +
                "  -x, --long=<x>   \u8b5b\ufffd\u86fb\u6662\uff7c\u609f\ufffd\u8375\u53d6\uff6f\u4e08\uff78\uff6a\u9697\ufffd\u9b1a\u918d\uff7b\u80b2\uff6b\uff6f\u86fb\uff76\u9a3e\ufffd\u8760\ufffd\u9a5b\uff7d\u8737\ufffd\u95be\uff6a\u8c7a\uff7b\u8709\ufffd\u83a0\ufffd\u8fda\uff79\u87b3\u5902\u566a\u9713\uff6c\u8375\u7259\uff7
a\u4e1e\ufffd\u793c\u7551\u83a0\u53d6\u9d2c\u9666\u5fa1\uff78\ufffd\u83a0\ufffd%n" +
                "                     \u8fda\uff79\u8c3f\u9811\u6843\u83f4\u61f6\uff7c\u68a7\uff6f\u6ccc\uff66\u3088\u6ed1\u8708\u753b\ufffd\ufffd\u9102\uff6e\u83a0\u4e3b\uff71\u4e1e\uff79\u7a42\uff78\u9854\u566a\u8b5f\u8749\uff78\uff6a\u83f4\u54b2\uff7d\uff6e\u7e32\u3086\uff78\uff7e\u8413\u533a\u64c2\u96b8\uff74\ufffd\uff7c\u7
941T52\u6248\u80b2\uff6b\uff6f\u8708\u222c\uff6e\uff78%n" +
                "                     \u9a3e\u590a\uff7f\ufffd\u873f\u9df9\ufffd\u30fbSC\u87c4\u793c\uff6c\uff66\u7e32\u3010\u87c4\u793c\uff6c\uff66\ufffd\uff7c\u609f\u9318\u9af1\uff62\u970d\u6ec9\uff78\u8d0b\uff78\uff64\u8373\uff6a\u9072\u6211\uff7a\u652f,y\u83f4\u54b2\uff7d\uff6e\u9027\ufffd\u8b28\uff70\u86df\uff7c\u8709\ufff
d\u8373\ufffd32\u9027\ufffd\u87c4\ufffd%n" +
                "                     \u96a8\uff66\ufffd\uff7c\u90c1\uff7f\u544e\u5f0d\u8373\uff7a\u83a0\ufffd\u8389\u62f6SCII\u9068\uff7a\u8b6c\uff7c\u87c4\u793c\uff6c\uff66\u8811\ufffd\u87cb\u5177\uff7c\u609f\uff79\uff76\u9a55\uff7f\u8811\ufffd\u8b17\uff67\u86fb\uff76\u87c4\u793c\uff6c\uff66\ufffd\uff7c\u4f1a\uff7c\u609f\uff7
0\ufffd\u8708\u753b\ufffd\ufffd\u9102\uff6e\u83a0\u4e3b\uff71\ufffd%n" +
                "                     \u87f7\u7a42\uff78\u9854\u566ax,y\u83f4\u54b2\uff7d\uff6e\u7e32\ufffd%n");
        assertEquals(expected, usageMessage);
    }
```