# Preview tab

The Preview tab builds sample rows from the feed's saved settings and shows them the way the feed will write them, with the Header and Footer text.

- It uses the same Products setting, conditions and fields as a real run.
- It shows up to 10 rows. With variants on, each variant row counts toward the 10.
- It stops after reading 5,000 records, so a condition that matches few products may show fewer than 10 rows.
- JSON is indented in the preview to make it readable. The real feed is written compact.
- The message above the rows reads "Showing N sample rows below."

The Preview tab shows saved settings only. Save after changing another tab, then open Preview.

The preview doesn't count how many records the whole feed will have. Run the feed to see that.
