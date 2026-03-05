**Step 1: Open Diskpart**

Press `Win + R`, type `diskpart`, and hit Enter. Click Yes on the UAC prompt.

**Step 2: Find your USB drive**

In the Diskpart window, type:
```
list disk
```
Identify your USB drive by its size (e.g., 8GB, 16GB, etc.). Note its number (e.g., Disk 1).

⚠️ **Be careful** — choosing the wrong disk will erase it!

**Step 3: Select and clean the USB**

Type these commands one at a time, pressing Enter after each:
```
select disk 1
```
*(replace `1` with your USB's disk number)*
```
clean
create partition primary
format fs=fat32 quick
assign
exit
```

That's it! Your USB will now show up as a normal storage drive in File Explorer, ready to use.

---

**Alternative (no commands needed):**

If you prefer a graphical tool, you can use **Rufus** (free) — open it, select your USB, and use the option to format it as a regular drive.
