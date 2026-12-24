# Lab 9 notes

## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array?
It leaves a gap in the keys (for example 0 and 2 after removing index 1) without renumbering.
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list?
array_filter preserves the original array keys of matching items; wrap the result in array_values() to reindex starting at 0.
3. What is the PHP equivalent of JavaScript's map, filter and reduce?
array_map(), array_filter(), and array_reduce().
4. What does usort need as its second argument, and what does <=> return?
A comparison callback function; the spaceship operator <=> returns -1 when left < right, 0 when equal, and 1 when left > right.
5. Why is an array of records the same shape as JSON?
A JSON array of objects maps directly to an indexed PHP array of associative arrays when decoded with json_decode($json, true).

## Task 2: storage
1. What does LOCK_EX do and why does a web application need it?
It acquires an exclusive file lock while writing so concurrent requests wait instead of writing at the same time.
2. What does loadEvents return when the file is damaged? Why not let the error show?
It catches JsonException and returns an empty array [], preventing crashes and avoiding exposing internal file paths or stack traces.
3. Why is the data folder blocked with .htaccess?
So visitors cannot directly download data/events.json over HTTP while PHP can still read it from disk.
4. What did the test page print for each row?
Events before: 6, Next id: 7, Saved with a temporary event: yes, Events while the temporary one exists: 7, findEvent(7) found it: yes, Restored the original list: yes, Events after restoring: 6.
5. What would happen to the data if two visitors saved at the same instant without a lock?
Their writes could interleave or overwrite each other, corrupting the JSON file or losing one visitor's changes.

## Task 3: list

| Address | Events shown |
| --- | --- |
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 4 |
| category=Talk&when=past | 0 |

1. What does `use ($category, $when, $q, $today)` do in the filter function?
It imports those outer-scope variables into the anonymous closure so the filter callback can read them.
2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work?
ISO YYYY-MM-DD puts largest units first with zero-padding, so alphabetical order matches chronological order.
3. Why are the flash messages looked up in an array instead of printed?
Printing raw $_GET["msg"] would allow reflected XSS or spoofed notices; whitelisting allows only fixed safe strings.
4. Which array functions calculate the statistics?
count(), array_filter(), array_sum(), array_column(), and array_count_values().

## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve?
After a valid POST, the server redirects to a GET URL so refreshing the page repeats the GET instead of resubmitting and duplicating the event.
2. Which function validated the seats? What does it return for "ten"?
filter_var() with FILTER_VALIDATE_INT and min_range/max_range options; it returns false for "ten".
3. How is the date validated (two checks)?
First, DateTimeImmutable::createFromFormat("!Y-m-d", $old["date"]) must succeed and format back identically to $old["date"]; second, it must not be earlier than new DateTimeImmutable("today").
4. What was the message when I changed the category value in DevTools?
"Choose a category from the list."
5. Where should text be escaped: when it is saved or when it is printed? Why?
When it is printed, so stored data remains exact for non-HTML outputs (such as CSV or JSON) while HTML output is protected against XSS.

## Task 5: delete and export

| Address | Status | What the page shows |
| --- | --- | --- |
| events.php | 200 | The events list page with stats, filters, and table |
| delete.php (typed in the address bar) | 405 | 405 Method Not Allowed: use the Delete button on the events page. |
| nonexistent.php | 404 | Apache Not Found page |
| data/events.json | 403 | Apache Forbidden page |
| export.php | 200 | Triggers download of events-2026-12-24.csv |

1. Why must delete use POST?
GET requests can be prefetched by browsers, crawled by bots, or triggered via an image tag; state-changing actions must use POST.
2. What do the two headers in export.php do?
Content-Type declares UTF-8 CSV data, and Content-Disposition: attachment tells the browser to download it with the given filename instead of displaying it inline.
3. Why does delete.php use basename() before unlink()?
It strips any directory components (such as ../) so only a file inside uploads/ can be deleted.
4. What does fputcsv do for a value that contains a comma?
It wraps the field in double quotes (and doubles any internal quotes) so spreadsheets keep it in one cell.

## Task 6: upload

| Test | Result |
| --- | --- |
| Normal PNG | Saved with a random 16-hex-character filename and shown as a thumbnail |
| File over 1 MB | Rejected with "The poster must be smaller than 1 MB." |
| fake.jpg (really text) | Rejected with "The poster must be a real JPG, PNG or WEBP image." |
| shell.png (really PHP) | Rejected with "The poster must be a real JPG, PNG or WEBP image." |

1. Why is the real type checked with finfo and not with the file name or the browser's type?
Both the extension and the client-supplied MIME header can be forged, whereas finfo inspects the file bytes on disk.
2. Why does the file get a random name?
To prevent path traversal, dangerous double extensions, and overwriting existing files.
3. What does .htaccess in uploads protect against?
It blocks execution of PHP script extensions and disables directory listing (Options -Indexes).
4. Which PHP settings limit upload size?
upload_max_filesize and post_max_size in php.ini.

## Task 7: attack table

| # | What I did | What happened | Code that stopped it |
| --- | --- | --- | --- |
| 1 | Added an event with title `<img src=x onerror=alert(1)>` | Rendered as literal text with no alert | `e()` using `htmlspecialchars(..., ENT_QUOTES, "UTF-8")` in `events.php` |
| 2 | Opened `events.php?q=<script>alert(1)</script>` | Rendered as literal text inside the search input | `value="<?= e($q) ?>"` in `events.php` |
| 3 | Opened `delete.php` directly in the address bar | Returned HTTP 405 and changed no data | `$_SERVER["REQUEST_METHOD"] !== "POST"` check and `http_response_code(405)` in `delete.php` |
| 4 | Sent POST to `delete.php` with `id=abc` via DevTools | Redirected to `events.php?msg=notfound` with no data changed | `filter_var($_POST["id"] ?? "", FILTER_VALIDATE_INT)` in `delete.php` |
| 5 | Uploaded a 2 MB image | Rejected with size error message; nothing saved | `$file["size"] > 1_000_000` check in `add.php` |
| 6 | Uploaded a text file renamed to `.png` | Rejected with real image error message; nothing saved | `finfo(FILEINFO_MIME_TYPE)` and `getimagesize()` checks in `add.php` |
| 7 | Opened `data/events.json` and `uploads/` in the browser | Returned 403 Forbidden and refused directory listing | `Require all denied` in `data/.htaccess` and `Options -Indexes` in `uploads/.htaccess` |
| 8 | Opened `api/events.php?id=1%20OR%201=1` | Returned HTTP 404 JSON error `{"error":"Event not found"}` | `filter_var($_GET["id"], FILTER_VALIDATE_INT)` and `sendJson(..., 404)` in `api/events.php` |

Something I would still improve (hint: CSRF tokens for forms, login for the admin pages, a real database): Add CSRF tokens to POST forms, require authenticated sessions for adding and deleting events, and move storage from JSON to MySQL.
