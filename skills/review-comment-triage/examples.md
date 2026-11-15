# Reply Examples and Phrase Bank

Supporting material for [SKILL.md](SKILL.md). Use these as calibration, not as templates to
copy word for word.

---

## Phrase bank

### Opening

- "Thanks for the review — good catches in here."
- "Thanks for going through this so carefully."
- "Appreciate the detailed pass, this helped."

Avoid: "Thank you so much for your incredibly valuable feedback." Over-thanking reads as nervous.

### Agreeing

- "You're right, fixing it now."
- "Good catch — that would break when the list is empty. Adding a guard and a test."
- "Agreed, that name is confusing. Renaming to `pendingScans`."

### Partly agreeing

- "The concern is real, though I think the cause is slightly different: the retry isn't the
  problem, the timeout is. Fixing that instead — let me know if you'd still like the retry
  changed too."
- "Agreed on the principle. I'd rather do it in a follow-up so this PR stays focused — opened
  #412 to track it."

### Disagreeing

- "I think this one's already covered — `auth.ts:31` rejects the request before it reaches here.
  Happy to add a test that makes it obvious if it wasn't clear from reading."
- "I checked this and the value can't be null at that point, since the caller validates it in
  `parseInput`. Did you have a different path in mind?"
- "I'd like to keep this as-is: the rest of the module uses the same pattern, so changing only
  this spot would make it less consistent. Very happy to change all of them in a separate PR."

Notice the shape: **evidence → position → open door.** Never just "no".

### Asking for clarification

- "Not sure I follow this one — do you mean the loading state, or the error state?"
- "Could you point me at the case where this fails? I couldn't reproduce it locally."

### Closing

- "I'll push the fixes shortly."
- "Pushed the changes for 1, 2, and 4 — left a note on 3."

---

## Worked example

### Input

> Reviewer left this on the PR:
>
> 1. The `fetchPets` function doesn't handle the error case, it'll crash the app.
> 2. Why are you using `useEffect` here? This should be react-query.
> 3. `petId` should be typed, it's `any` right now.
> 4. This whole file should probably be split up, it's getting long.

### Output

```markdown
## Verdicts

| # | Comment | Verdict | Severity | Evidence |
|---|---------|---------|----------|----------|
| C1 | `fetchPets` has no error handling | Already handled | — | `src/api/client.ts:58` |
| C2 | Should use react-query instead of `useEffect` | Preference | Nice to have | `package.json` — react-query not a dependency |
| C3 | `petId` is typed `any` | Valid | Should fix | `src/screens/PetList.tsx:14` |
| C4 | File is too long, should be split | Out of scope | Nice to have | 340 lines, 3 components |

**C1** — errors are caught one layer up: `client.ts:58` wraps every request in a try/catch and
rethrows a typed `ApiError`, which the screen's error boundary renders. There is no crash path,
but there is no test asserting it either, which is likely why it looked missing.

**C2** — react-query isn't in the project yet, so this would mean adding a dependency and a
provider. Reasonable direction, but too big for this PR.

**C3** — correct. `petId` comes in untyped from the route params and flows into `fetchPets`.

**C4** — agreed in principle, but splitting the file here would bury the actual change in
the diff.

## Suggested reply

> Thanks for the review!
>
> 1. Errors are actually handled a level up — `client.ts:58` catches them and rethrows an
>    `ApiError`, which the error boundary picks up. It's not obvious from this file though, so
>    I'll add a test that covers the failure path.
> 2. Good idea long-term. We don't have react-query in the project yet, so I'd rather not add it
>    in this PR — happy to open a ticket for it if you agree?
> 3. You're right, fixing that now — typing it as `string` from the route params.
> 4. Agreed it's getting long. I'd like to split it separately so this diff stays readable —
>    I'll open a follow-up.

## Fix plan

1. **Type `petId` properly** (C3) — replace `any` with `string` from the typed route params,
   and follow the type through `fetchPets`.
   - Files: `src/screens/PetList.tsx`, `src/api/pets.ts`
   - Verify: `npm run typecheck`
   - Risk: low — type-only change, no runtime behavior affected.

2. **Add a regression test for the error path** (C1) — assert that a failed `fetchPets` surfaces
   an `ApiError` and renders the error state rather than crashing.
   - Files: `src/screens/__tests__/PetList.test.tsx`
   - Verify: `npm test PetList`
   - Risk: low — test-only, documents behavior that already exists.

**Deferred:** C2 (needs a new dependency, propose as a ticket), C4 (refactor in a separate PR)
```

---

## Anti-examples

**Too defensive:**

> "This is already handled, as I explained in the previous PR. Please read the code before
> commenting."

**Too submissive:**

> "You're totally right about everything, sorry! I'll change all of it right away."

Caving on comment 1 above means writing error handling the code already has, and caving on 2
means a dependency nobody agreed to. Politeness is not the same as agreement.

**Too vague:**

> "Thanks, I'll take a look at these and get back to you."

Leaves the reviewer with nothing to act on and guarantees another round trip.
