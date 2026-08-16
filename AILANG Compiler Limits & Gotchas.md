# AILANG Compiler Limits & Gotchas

## 6 Parameter Limit on Functions

**CRITICAL:** Functions must have 6 or fewer parameters. The x86-64 calling convention passes the first 6 args in registers (RDI, RSI, RDX, RCX, R8, R9). Arguments 7+ go on the stack, and the AILANG compiler has a bug handling stack-based parameters.

**Symptoms:** Segfault when calling function with >6 params.

**Workaround:** 
```ailang
// BAD - 10 params, will crash
Battle_Start(a, b, c, d, e, f, g, h, i, j)

// GOOD - 6 params, set rest directly
Battle_Start(a, b, c, d, e, f)
SomeFixedPool.g = g
SomeFixedPool.h = h
SomeFixedPool.i = i
SomeFixedPool.j = j
```

Alternative: Pass an Address to a struct containing all data.

---

## FixedPool Address Storage Bug

Storing an Address (pointer) in a FixedPool field, then reading it from a different function, corrupts the pointer value. Integer fields work fine.

**Symptoms:** Segfault when accessing `FixedPool.some_address` from another function.

**Workaround:** Don't store raw addresses. Instead, allocate a buffer and copy the data:

```ailang
// BAD - stores pointer, corrupts across function calls
Battle_Enemy.name = monster_name

// GOOD - allocate buffer in Init, copy data
Battle_Enemy.name_buffer = Allocate(32)  // in Init

// Then copy string contents
i = 0
WhileLoop LessThan(i, 31) {
    ch = GetByte(monster_name, i)
    SetByte(Battle_Enemy.name_buffer, i, ch)
    IfCondition EqualTo(ch, 0) ThenBlock: { BreakLoop }
    i = Add(i, 1)
}
```

---

## Other Notes

- Always call `*_Init()` functions before using a library's features
- `Battle_Init()` must be called in `DND_Init` before any combat
- TUI blocks stdout - use `TUI_Shutdown()` before `PrintString()` for debugging