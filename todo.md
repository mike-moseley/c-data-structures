# TODO

## slice:

Implement a `growSliceTo(new_cap)` that grows the cap to a specific size
refactor in miSHa once completed.

## str_slice: string builder wrapper over slice_t

A `str_slice_t` (typedef of `slice_t`) with `element_size = sizeof(char)` for use as a dynamic string/string builder.

### Planned API
- `createStrSlice(size_t initial_len)` — wraps `createSlice(sizeof(char), initial_len)`
- `appendStrSlice(str_slice_t *slice, char c)` — single char append
- `appendStrSliceArr(str_slice_t *slice, char *s)` — bulk append via `strlen` + `memcpy`
- `freeStrSlice(str_slice_t *slice)` — wraps `freeSlice(slice, NULL)` (chars need no individual freeing)

### Open design question
`growSlice` is `static` in `slice.c` so it can't be called from `str_slice.c`.
`appendStrSliceArr` needs capacity for `strlen(s)` chars before it can `memcpy`.
Decide: expose a `reserveSlice(slice_t *, size_t n)` public function, or find another way to ensure capacity from outside `slice.c`.

### Files
New `include/str_slice.h` and `src/str_slice.c`. Remember to add a block in `CMakeLists.txt`.

---

## hash_map: write tests for swapIntoHashMap

Cover: overwrite (old value returned), new insert (no old value), `out_old_value == NULL` (no crash), string-mode map (`CDS_ERR_INVALID`).

---

## hash_map: sync swapIntoHashMap into miSHa vendor copy
