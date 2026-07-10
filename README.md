# DWG Designer Editor

A small, standalone editor for **DLD (Digital Logic Designer)** circuit
files (`.dwg`). It opens and saves the same file format the original
`DLD.jar` application uses — reverse engineered from the decompiled
sources you provided — but as a completely separate, lightweight tool.
It doesn't need Java or DLD.jar installed at all.

It's built for one job: **viewing and changing the "Designer Name" field
that DLD stores inside every saved circuit file** (the same field the
app's own "Edit Designer" menu writes, but without DLD's restriction that
blocks changing it once a circuit already has components in it).

## Files

- `dwg_codec.py` — the core logic: decrypts/encrypts `.dwg` files and
  locates/replaces the designer-name field. No UI; can be reused in
  your own scripts.
- `dwg_designer_editor.py` — the desktop GUI editor (Tkinter).

## How it works

A `.dwg` file from DLD is not AutoCAD's DWG format — it's DLD's own
plain-text circuit description, encrypted with single-DES (ECB mode,
PKCS5 padding):

```
digest      = MD5(plaintext circuit description)      # 16 bytes
DES key     = first 8 bytes of hex(digest)             # 8 ASCII chars
ciphertext  = DES-ECB-encrypt(plaintext, DES key)
file bytes  = digest[0:8] + ciphertext + digest[8:16]
```

The plaintext circuit description ends like this:

```
...
END
<Designer Name>
<Drawing Width>      (only present in newer files)
<Drawing Height>      (only present in newer files)
```

This tool decrypts the file, finds that `<Designer Name>` line, lets you
change it, then re-derives the key from the *new* plaintext's MD5 and
re-encrypts — exactly what DLD itself does on save. Everything else in
the file (all components, tracks, junctions, text nodes, width, height)
is left byte-for-byte untouched.

I verified this against all 68 sample `.dwg` files in your `DLD.zip`:
decrypting, making no changes, and re-encrypting reproduces the original
file **exactly, byte for byte**, and editing the designer name only
changes that one field.

## Requirements

```
pip install pycryptodome
```

(Tkinter ships with most standard Python installs; on some Linux distros
you may need to separately install it, e.g. `apt install python3-tk`.)

## Running the GUI

```
python dwg_designer_editor.py
```

1. **File → Open .dwg...** and pick a circuit file.
2. The current designer name appears in the "Designer Name" field, and
   the full decrypted circuit text is shown below (read-only, so you can
   confirm nothing else changed).
3. Edit the name.
4. **Save** to overwrite the file, or **Save As...** to write a new one.

## Using the codec without the GUI

```python
import dwg_codec as dc

# Just read the current designer name
name = dc.read_designer_name("MyCircuit.dwg")

# Change it (in place, or to a new file)
dc.write_designer_name("MyCircuit.dwg", "New Designer Name")
dc.write_designer_name("MyCircuit.dwg", "New Designer Name", out_path="MyCircuit_edited.dwg")

# Or work with the document object directly
doc = dc.load_dwg("MyCircuit.dwg")
print(doc.designer_name)
dc.save_dwg("MyCircuit.dwg", doc, "Another Name")
```

## Note on scope

This editor only touches the designer-name field. DLD's file format does
not separately store a "circuit name" anywhere inside the `.dwg` file
itself (only the designer name is persisted) — the on-screen circuit
name in DLD comes from the file name, not from data inside the file.
