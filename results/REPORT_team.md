# huskyutils: the open issues

Seven fixes have been verified and are ready for review: #1 (slug double hyphens and trailing hyphen), #2 (shared payment losing a cent), #4 (delivery date skipping the weekend), #5 (overlapping delivery windows after merging), #6 (1 kg package charged $9 shipping), #8 (median wrong for an even number of days), and #10 (product card description overflow). Each passed verification in one round. No issue is marked as still needing a person. Three issues were closed without a code change: #3 (word_count on "don't stop"), #7 (free shipping over $50), and #9 (5 kg package in the heavy tier).

| Issue | Triage | What happened |
|---|---|---|
| #1 Slugs have double hyphens and a hyphen at the end | bug | fix verified, 1 verifier round(s) |
| #2 Shared payment loses a cent | bug | fix verified, 1 verifier round(s) |
| #3 word_count says "don't stop" is 2 words | not_a_bug | closed, no code change |
| #4 Delivery date skips over the weekend wrong | bug | fix verified, 1 verifier round(s) |
| #5 Delivery windows overlap after merging | bug | fix verified, 1 verifier round(s) |
| #6 A 1 kg package is charged $9 shipping | bug | fix verified, 1 verifier round(s) |
| #7 Free shipping for orders over $50 | enhancement | closed, no code change |
| #8 Median on the sales dashboard is wrong for an even number of days | bug | fix verified, 1 verifier round(s) |
| #9 5 kg package should be in the heavy tier | not_a_bug | closed, no code change |
| #10 Product card description runs past the edge of the card | bug | fix verified, 1 verifier round(s) |

## #1: Slugs have double hyphens and a hyphen at the end

**Triage:** bug. slugify replaces each non-alphanumeric character with a hyphen individually, not collapsing runs, and never strips leading/trailing hyphens. The docstring promises single hyphens per run and no leading/trailing hyphen, so the code contradicts its spec.

**Fix** (fix verified): slugify emitted one hyphen per non-alphanumeric character and never stripped edges, so runs produced "--" and trailing "-". Now runs collapse to a single hyphen and leading/trailing hyphens are stripped. The docstring also requires accents removed (é→e), which the code did not do, so I added NFKD ASCII folding before the loop.

```diff
--- a/huskyutils/text.py
+++ b/huskyutils/text.py
@@ -1,4 +1,6 @@
 """Text helpers for product pages."""
+
+import unicodedata
 
 
 def slugify(title):
@@ -13,10 +15,17 @@
         slugify("USB-C Dock (2nd gen)") == "usb-c-dock-2nd-gen"
         slugify("Crème Brûlée Mug") == "creme-brulee-mug"
     """
+    # Strip accents: decompose, then drop anything that is not ASCII.
+    text = unicodedata.normalize("NFKD", title.lower()).encode("ascii", "ignore").decode("ascii")
     out = []
-    for ch in title.lower():
-        out.append(ch if ch.isalnum() else "-")
-    return "".join(out)
+    for ch in text:
+        if ch.isalnum():
+            out.append(ch)
+        elif out and out[-1] != "-":
+            # Collapse each run of other characters into one hyphen.
+            out.append("-")
+    # Remove a trailing hyphen left by a run at the end of the title.
+    return "".join(out).strip("-")
 
 
 def word_count(text):
```

**Verifier:** Wrote tests/test_issue.py in both folders from the issue and the slugify docstring (issue examples, all three docstring examples, no "--", no leading/trailing hyphen, empty result for no letters/digits, lowercase ASCII).
original/: `python -m unittest discover -s tests -v` -> Ran 31 tests, FAILED (failures=5). The issue tests fail: 'hello--world--t-shirt' != 'hello-world-t-shirt'; 'usb-c-dock--2nd-gen-' != 'usb-c-dock-2nd-gen'; '-hd-' != 'hd'; '-------' != ''.
fixed/: same command -> Ran 31 tests, OK (all 31 pass, including the 6 new issue tests and the existing test_text.py tests).

<details><summary>The verifier's test</summary>

```python
import unittest

from huskyutils.text import slugify


class TestSlugifyIssue1(unittest.TestCase):
    def test_issue_examples(self):
        self.assertEqual(slugify("Hello, World! T-shirt"), "hello-world-t-shirt")
        self.assertEqual(slugify("Webcam (HD)"), "webcam-hd")

    def test_docstring_examples(self):
        self.assertEqual(slugify("Wireless Headphones"), "wireless-headphones")
        self.assertEqual(slugify("USB-C Dock (2nd gen)"), "usb-c-dock-2nd-gen")
        self.assertEqual(slugify("Crème Brûlée Mug"), "creme-brulee-mug")

    def test_no_double_hyphens(self):
        self.assertNotIn("--", slugify("Hello, World! T-shirt"))
        self.assertNotIn("--", slugify("a -- b"))

    def test_no_leading_or_trailing_hyphen(self):
        self.assertEqual(slugify("(HD)"), "hd")
        self.assertEqual(slugify("  ...Webcam!!!  "), "webcam")
        self.assertFalse(slugify("Webcam (HD)").endswith("-"))
        self.assertFalse(slugify("!!Webcam").startswith("-"))

    def test_empty_when_no_letters_or_digits(self):
        self.assertEqual(slugify("!!! ---"), "")
        self.assertEqual(slugify(""), "")

    def test_lowercase_ascii(self):
        self.assertEqual(slugify("HELLO"), "hello")


if __name__ == "__main__":
    unittest.main()
```

</details>

## #2: Shared payment loses a cent

**Triage:** bug. Docstring says shares sum to exactly cents, first shares get extra cent, and gives split_amount(1000, 3) == [334, 333, 333]. Code returns [333, 333, 333] which sums to 999 and ignores remainder. Real bug.

**Fix** (fix verified): split_amount used floor division, so the remainder cents were dropped (1000/3 gave [333,333,333]) and negative amounts floored away from the positive split. It now splits the absolute value with divmod, gives the extra cents to the first shares as the docstring specifies, and reapplies the sign.

```diff
--- a/huskyutils/money.py
+++ b/huskyutils/money.py
@@ -12,5 +12,6 @@
         split_amount(1000, 3) == [334, 333, 333]
         split_amount(-1000, 3) == [-334, -333, -333]
     """
-    share = cents // people
-    return [share] * people
+    sign = -1 if cents < 0 else 1
+    base, extra = divmod(abs(cents), people)
+    return [sign * (base + 1) if i < extra else sign * base for i in range(people)]
```

**Verifier:** Wrote tests/test_issue.py in both folders from the issue and the split_amount docstring (all three docstring examples, exact sum, one person, shares differ by at most one). original/: 31 tests run, 3 failures in test_issue (split_amount(1000,3) returned [333,333,333], sum 999; negative case returned [-334,-334,-334]); the rest pass. fixed/: 31 tests run, all OK, including the new test_issue tests and the existing test_money, test_shipping, test_stats, test_text, test_cards, test_dates, test_intervals suites. Commands: cd <folder> && python -m unittest discover -s tests -v. The fix puts the extra cent on the first shares, as the docstring specifies, rather than on the last person as the issue suggested; the docstring is the spec, so this is accepted.

<details><summary>The verifier's test</summary>

```python
import unittest

from huskyutils.money import split_amount


class TestIssue2(unittest.TestCase):
    def test_docstring_even(self):
        self.assertEqual(split_amount(900, 3), [300, 300, 300])

    def test_docstring_uneven_first_get_extra(self):
        self.assertEqual(split_amount(1000, 3), [334, 333, 333])

    def test_docstring_negative(self):
        self.assertEqual(split_amount(-1000, 3), [-334, -333, -333])

    def test_issue_sum_is_exact(self):
        self.assertEqual(sum(split_amount(1000, 3)), 1000)

    def test_one_person(self):
        self.assertEqual(split_amount(1000, 1), [1000])

    def test_shares_differ_by_at_most_one(self):
        shares = split_amount(1000, 3)
        self.assertLessEqual(max(shares) - min(shares), 1)


if __name__ == "__main__":
    unittest.main()
```

</details>

## #3: word_count says "don't stop" is 2 words

**Triage:** not_a_bug. word_count's docstring says words are whitespace-separated and punctuation stays attached, so "don't" is one word. The code returns len(text.split()), which gives 2 for "don't stop". This matches the docstring, so the reporter expected a different behavior (expanding contractions) that the spec does not promise.

## #4: Delivery date skips over the weekend wrong

**Triage:** bug. add_business_days(Thu 2026-11-05, 3) computes start + 3 calendar days = Sun 11-08, then skips weekend to Mon 11-09. It does not count business days; it adds calendar days then skips non-business days. Docstring says the result is the date 3 business days after start, so the code violates it. Reporter's expected Tuesday 11-10 matches the spec.

**Fix** (fix verified): add_business_days added calendar days and then skipped weekends/holidays, so it counted weekend days as business days. It now steps forward one day at a time and only decrements the remaining count on business days that are not holidays, matching the docstring (Thu 11-05 + 3 gives Tue 11-10).

```diff
--- a/huskyutils/dates.py
+++ b/huskyutils/dates.py
@@ -15,7 +15,10 @@
     """
     if days == 0:
         return start
-    result = start + timedelta(days=days)
-    while result.weekday() >= 5 or result in holidays:
-        result += timedelta(days=1)
-    return result
+    current = start
+    remaining = days
+    while remaining > 0:
+        current += timedelta(days=1)
+        if current.weekday() < 5 and current not in holidays:
+            remaining -= 1
+    return current
```

**Verifier:** Read the issue and the add_business_days docstring (the spec), then wrote tests/test_issue.py in both folders. It covers the issue example, the docstring examples (including the holiday case), days=0 on a weekend, that every result is a weekday, and Friday/Saturday +1 landing on Monday.

Commands: `cd /home/daytona/original && python -m unittest discover -s tests -v` and the same in /home/daytona/fixed.

original/: 32 tests run, 1 failure. test_issue_example_thursday_plus_3_business_days fails with `AssertionError: datetime.date(2026, 11, 9) != datetime.date(2026, 11, 10)`. This reproduces the issue.

fixed/: 32 tests run, all OK (exit code 0). This includes the existing test_dates.py tests and my 7 issue tests.

<details><summary>The verifier's test</summary>

```python
import unittest
from datetime import date

from huskyutils.dates import add_business_days


class TestIssue4(unittest.TestCase):
    def test_issue_example_thursday_plus_3_business_days(self):
        # Thu 2026-11-05 + 3 business days = Fri 11-06, Mon 11-09, Tue 11-10
        self.assertEqual(add_business_days(date(2026, 11, 5), 3), date(2026, 11, 10))

    def test_docstring_example_one_day_over_weekend(self):
        self.assertEqual(add_business_days(date(2026, 11, 6), 1), date(2026, 11, 9))

    def test_docstring_example_with_holiday(self):
        self.assertEqual(
            add_business_days(date(2026, 11, 6), 1, holidays={date(2026, 11, 9)}),
            date(2026, 11, 10),
        )

    def test_zero_days_returns_start_even_on_weekend(self):
        self.assertEqual(add_business_days(date(2026, 11, 7), 0), date(2026, 11, 7))

    def test_result_is_always_business_day(self):
        start = date(2026, 11, 1)
        for n in range(1, 30):
            result = add_business_days(start, n)
            self.assertLess(result.weekday(), 5, f"days={n} gave {result}")
            self.assertGreater(result, start)

    def test_friday_plus_one_is_monday(self):
        self.assertEqual(add_business_days(date(2026, 11, 6), 1), date(2026, 11, 9))

    def test_saturday_plus_one_is_monday(self):
        self.assertEqual(add_business_days(date(2026, 11, 7), 1), date(2026, 11, 9))


if __name__ == "__main__":
    unittest.main()
```

</details>

## #5: Delivery windows overlap after merging

**Triage:** bug. The docstring says the input can be in any order and the result is sorted by start time. The code iterates the input without sorting, so unsorted input gives [[8,10],[1,6]], which violates the spec. This is a bug.

**Fix** (fix verified): merge_intervals iterated the input without sorting, so out-of-order windows were merged incorrectly (e.g. [[8,10],[1,3],[2,6]] gave [[8,10],[1,6]]). I now iterate over sorted(intervals, key=start), which returns a new list and leaves the input untouched.

```diff
--- a/huskyutils/intervals.py
+++ b/huskyutils/intervals.py
@@ -14,7 +14,7 @@
         merge_intervals([[1, 4], [4, 5]]) == [[1, 5]]
     """
     merged = []
-    for start, end in intervals:
+    for start, end in sorted(intervals, key=lambda pair: pair[0]):
         if merged and start <= merged[-1][1]:
             merged[-1][1] = max(merged[-1][1], end)
         else:
```

**Verifier:** Wrote tests/test_issue.py (7 tests: the issue example, both docstring examples, any-order sorting, empty input, input not mutated, returned list is new) into both folders.
original/: `python -m unittest discover -s tests -v` -> Ran 32 tests, FAILED (failures=3): test_issue_example_unordered returns [[8, 10]] instead of [[1, 6], [8, 10]]; test_any_order_sorted_by_start and test_input_not_modified fail the same way. So the tests reproduce the issue.
fixed/: same command -> Ran 32 tests, OK. All 25 existing tests and all 7 new tests pass. The fix (sorted(intervals, key=start)) keeps the input unmodified, as the docstring requires.

<details><summary>The verifier's test</summary>

```python
import copy
import unittest

from huskyutils.intervals import merge_intervals


class TestIssue5(unittest.TestCase):
    def test_issue_example_unordered(self):
        self.assertEqual(merge_intervals([[8, 10], [1, 3], [2, 6]]), [[1, 6], [8, 10]])

    def test_docstring_example_1(self):
        self.assertEqual(merge_intervals([[1, 3], [2, 6], [8, 10]]), [[1, 6], [8, 10]])

    def test_docstring_example_2_touching(self):
        self.assertEqual(merge_intervals([[1, 4], [4, 5]]), [[1, 5]])

    def test_any_order_sorted_by_start(self):
        self.assertEqual(
            merge_intervals([[20, 25], [5, 7], [1, 3], [6, 9], [2, 4]]),
            [[1, 4], [5, 9], [20, 25]],
        )

    def test_empty(self):
        self.assertEqual(merge_intervals([]), [])

    def test_input_not_modified(self):
        data = [[8, 10], [1, 3], [2, 6]]
        snapshot = copy.deepcopy(data)
        result = merge_intervals(data)
        self.assertEqual(data, snapshot)
        self.assertEqual(result, [[1, 6], [8, 10]])

    def test_returns_new_list(self):
        data = [[1, 2], [3, 4]]
        result = merge_intervals(data)
        result[0][1] = 99
        self.assertEqual(data, [[1, 2], [3, 4]])


if __name__ == "__main__":
    unittest.main()
```

</details>

## #6: A 1 kg package is charged $9 shipping

**Triage:** bug. The docstring says up to and including 1 kg costs 500. The code uses `weight_kg < 1` for the 500 branch, so exactly 1 kg falls through to the 900 branch. This contradicts the spec, so it is a bug.

**Fix** (fix verified): The 500-cent branch used `weight_kg < 1`, so a package of exactly 1 kg was priced at 900 cents, contradicting the docstring's "up to and including 1 kg." Changed the comparison to `weight_kg <= 1`; no other lines were touched.

```diff
--- a/huskyutils/shipping.py
+++ b/huskyutils/shipping.py
@@ -12,7 +12,7 @@
         shipping_cost(0.4) == 500
         shipping_cost(5.2) == 1100
     """
-    if weight_kg < 1:
+    if weight_kg <= 1:
         return 500
     if weight_kg <= 5:
         return 900
```

**Verifier:** Wrote tests/test_issue.py in both folders from the issue and docstring (1 kg -> 500, docstring examples 0.4 -> 500 and 5.2 -> 1100, 1.01 -> 900, 5 -> 900, 5.01 -> 1100, 6 -> 1100, 6.5 -> 1300).
Ran `python -m unittest discover -s tests -v` in original/: 32 tests, 1 failure: test_exactly_1kg_is_500 (AssertionError: 900 != 500). The test reproduces the issue.
Ran the same command in fixed/: 32 tests, all OK, exit 0. The fix changes `weight_kg < 1` to `weight_kg <= 1` and nothing else.

<details><summary>The verifier's test</summary>

```python
import unittest

from huskyutils.shipping import shipping_cost


class TestIssue6(unittest.TestCase):
    def test_exactly_1kg_is_500(self):
        self.assertEqual(shipping_cost(1), 500)

    def test_docstring_examples(self):
        self.assertEqual(shipping_cost(0.4), 500)
        self.assertEqual(shipping_cost(5.2), 1100)

    def test_just_over_1kg_is_900(self):
        self.assertEqual(shipping_cost(1.01), 900)

    def test_exactly_5kg_is_900(self):
        self.assertEqual(shipping_cost(5), 900)

    def test_just_over_5kg_is_1100(self):
        self.assertEqual(shipping_cost(5.01), 1100)

    def test_6kg_is_1100(self):
        self.assertEqual(shipping_cost(6), 1100)

    def test_6_5kg_is_1300(self):
        self.assertEqual(shipping_cost(6.5), 1300)


if __name__ == "__main__":
    unittest.main()
```

</details>

## #7: Free shipping for orders over $50

**Triage:** enhancement. The issue asks for a new feature: free shipping for orders over $50. shipping_cost's docstring defines weight-based pricing only and makes no promise about order totals, so this is a request for something the docstring does not promise.

## #8: Median on the sales dashboard is wrong for an even number of days

**Triage:** bug. median returns ordered[len//2] without averaging the two middle values for even-length lists. For [10,20,30,40] it returns 30, but the docstring says the average of the two middle values (25). This contradicts the spec.

**Fix** (fix verified): median returned only ordered[len//2], so for even-length lists it gave the upper middle value (median([10,20,30,40]) == 30). It now averages the two middle values for even lengths and keeps returning the middle value for odd lengths; the list is still not modified.

```diff
--- a/huskyutils/stats.py
+++ b/huskyutils/stats.py
@@ -11,4 +11,8 @@
         median([4, 1, 3, 2]) == 2.5
     """
     ordered = sorted(values)
-    return ordered[len(ordered) // 2]
+    n = len(ordered)
+    mid = n // 2
+    if n % 2 == 1:
+        return ordered[mid]
+    return (ordered[mid - 1] + ordered[mid]) / 2
```

**Verifier:** Wrote tests/test_issue.py in both folders (issue example median([10,20,30,40])==25, both docstring examples, odd/unordered, single value, two values, input not modified).
original/: `python -m unittest discover -s tests -v` -> FAILED (failures=3): test_issue_example_even_count gives 30 != 25; test_docstring_even gives 3 != 2.5; test_two_values gives 9 != 5. So the tests reproduce the bug.
fixed/: same command -> Ran 32 tests, OK, exit 0. All pre-existing tests (cards, dates, intervals, money, shipping, stats, text) pass along with the new ones.

<details><summary>The verifier's test</summary>

```python
import unittest

from huskyutils.stats import median


class TestIssue8Median(unittest.TestCase):
    def test_issue_example_even_count(self):
        # Issue #8: median([10, 20, 30, 40]) should be 25, not 30.
        self.assertEqual(median([10, 20, 30, 40]), 25)

    def test_docstring_odd(self):
        self.assertEqual(median([3, 1, 2]), 2)

    def test_docstring_even(self):
        self.assertEqual(median([4, 1, 3, 2]), 2.5)

    def test_odd_unordered(self):
        self.assertEqual(median([50, 10, 40, 20, 30]), 30)

    def test_single_value(self):
        self.assertEqual(median([7]), 7)

    def test_two_values(self):
        self.assertEqual(median([9, 1]), 5)

    def test_input_not_modified(self):
        values = [4, 1, 3, 2]
        median(values)
        self.assertEqual(values, [4, 1, 3, 2])


if __name__ == "__main__":
    unittest.main()
```

</details>

## #9: 5 kg package should be in the heavy tier

**Triage:** not_a_bug. Docstring says over 5 kg costs $9 plus $2 per started kg; up to and including 5 kg is $9.00. Code returns 900 for 5, matching the docstring. The reporter wants a different tier boundary, which is a behavior change, not a bug.

## #10: Product card description runs past the edge of the card

**Triage:** bug. truncate returns text[:limit] + "...", so the result is limit+3 characters (33 here), violating the docstring's guarantee of at most limit characters and the no-cut-words rule. The code is clearly buggy versus its docstring.

**Fix** (fix verified): truncate sliced text[:limit] and appended "...", giving limit+3 characters and cutting words mid-way. It now keeps whole words within a limit-3 budget (joined by single spaces, no space before "..."), falling back to text[:limit-3] + "..." only when the first word doesn't fit, as the docstring specifies.

```diff
--- a/huskyutils/cards.py
+++ b/huskyutils/cards.py
@@ -15,4 +15,15 @@
     """
     if len(text) <= limit:
         return text
-    return text[:limit] + "..."
+    budget = limit - 3
+    kept = []
+    length = 0
+    for word in text.split():
+        needed = len(word) if not kept else length + 1 + len(word)
+        if needed > budget:
+            break
+        length = needed
+        kept.append(word)
+    if not kept:
+        return text[:budget] + "..."
+    return " ".join(kept) + "..."
```

**Verifier:** Wrote tests/test_issue.py in both folders from the issue and the truncate docstring (both docstring examples, the length-<=limit guarantee, exact-limit unchanged, whole-word rule, no space before "...", and the limit-3 fallback). I corrected one of my own expectations (fallback for limit 10 is "Superca...", 7 chars + "..."), since the fixer's output was right.
original/: `python -m unittest discover -s tests -v` -> 6 of my issue tests FAIL (e.g. docstring long-text case gives 'Wireless noise-cancelling head...' instead of 'Wireless noise-cancelling...'; issue result length 33 > 30). Those are the reproductions.
fixed/: same command -> Ran 34 tests, OK. All existing tests and all 11 of my issue tests pass.

<details><summary>The verifier's test</summary>

```python
import unittest

from huskyutils.cards import truncate


class TestIssue10Truncate(unittest.TestCase):
    def test_docstring_example_short_text_unchanged(self):
        self.assertEqual(truncate("Wireless headphones", 30), "Wireless headphones")

    def test_docstring_example_long_text(self):
        self.assertEqual(
            truncate("Wireless noise-cancelling headphones with case", 30),
            "Wireless noise-cancelling...",
        )

    def test_issue_result_fits_limit(self):
        s = truncate("Wireless noise-cancelling headphones with case", 30)
        self.assertLessEqual(len(s), 30)

    def test_exactly_limit_unchanged(self):
        text = "a" * 30
        self.assertEqual(truncate(text, 30), text)

    def test_one_over_limit_is_truncated_and_fits(self):
        s = truncate("Wireless headphones x", 20)
        self.assertLessEqual(len(s), 20)
        self.assertTrue(s.endswith("..."))
        self.assertEqual(s, "Wireless...")

    def test_no_space_before_ellipsis(self):
        s = truncate("Wireless noise-cancelling headphones with case", 30)
        self.assertFalse(s.endswith(" ..."))

    def test_no_word_cut_in_middle(self):
        s = truncate("Wireless noise-cancelling headphones with case", 30)
        body = s[:-3]
        self.assertEqual(body.split(), ["Wireless", "noise-cancelling"])
        self.assertTrue("Wireless noise-cancelling headphones with case".startswith(body))

    def test_fallback_when_first_word_too_long(self):
        # Not even the first word fits: first limit-3 chars then "..."
        self.assertEqual(truncate("Supercalifragilistic", 10), "Superca...")

    def test_fallback_result_length(self):
        s = truncate("Supercalifragilistic", 10)
        self.assertLessEqual(len(s), 10)


if __name__ == "__main__":
    unittest.main()
```

</details>