# Native succession and influence extension

Windows x64 extension for the exact CK3 1.21.1.1 executable whose SHA-256 is:

```text
15c966f3133490915d540c141a7bbb1f3ec08d67e8ba55ae922c86ec8347a48a
```

This is an experimental native extension. A successful build and offline audit
do not establish in-game compatibility. In-game verification has not been run.
No installed game files need to be replaced.

## Election candidate sets

The extension adds `type = all_living_characters` to named `character_sets` in
`common/succession_election`. Each set can have its own existing `limit` and
`priority_value`. Set names remain freely chosen by the mod.

For example, the candidate block for county residents can be written as:

```text
candidates = {
    character_sets = {
        county_local_residents = {
            type = all_living_characters
            limit = {
                OR = {
                    AND = {
                        is_landed = yes
                        capital_county = scope:title
                    }
                    AND = {
                        is_landed = no
                        OR = {
                            AND = {
                                exists = domicile
                                domicile = {
                                    domicile_location.county = scope:title
                                }
                            }
                            is_courtier_of = scope:holder
                        }
                    }
                }
            }
        }
    }
}
```

Inside `limit`, `root` is the candidate, `scope:title` is the election title,
and `scope:holder` is its holder. The source is evaluated whenever the engine
rebuilds the election's candidates. Native insertion applies its normal heir
eligibility, duplicate removal, and the set's local and common limits.
Gender, faith, and other succession restrictions still come from the title's
effective succession rules. Candidate scoring uses the election's existing
`candidate_score` or `candidate_score_value` interface.

The source can also appear under `electors`, where the native requirement that
electors be rulers continues to apply.

Every use scans the engine's living-character source. A broad source used by
many simultaneous elections can be expensive; performance has not been measured.

## Appointment candidates

Definitions in `common/succession_appointment` accept four additional fields:

| Field | Default | Behavior |
| --- | --- | --- |
| `candidate_source` | Native sources | `all_living_characters` replaces the entire final pool, including invested candidates. |
| `candidate_limit` | No additional filter | A character trigger with the candidate as `root` and the appointment title as `scope:title`. |
| `use_native_candidate_validation` | `yes` | Set `no` to let the custom limit decide eligibility for living characters, including the incumbent and higher-tier rulers. |
| `use_independent_appointment` | `no` | Set `yes` to keep this title as its own appointment target instead of redirecting it to the holder's primary or grouped title. |

For example, Falen's `county_local_council` uses:

```text
candidate_source = all_living_characters
use_native_candidate_validation = no
use_independent_appointment = yes
candidate_limit = {
    OR = {
        AND = {
            is_landed = yes
            capital_county = scope:title
        }
        AND = {
            is_landed = no
            OR = {
                AND = {
                    exists = domicile
                    domicile = {
                        domicile_location.county = scope:title
                    }
                }
                is_courtier_of = scope:title.holder
            }
        }
    }
}
```

Native validation normally excludes the incumbent and applies age, succession,
government, realm, tier, and cooldown restrictions. With validation disabled,
add any desired restrictions explicitly to `candidate_limit`. Life/character-ID
checks still apply. Eligibility is also used by native validation callers, so
the final explicit-source pass cannot reapply those native exclusions.

`candidate_limit` can also filter the existing native pool without replacing its
source. Invalid custom source names or boolean values produce an empty pool and
a log entry. Unconfigured appointment types retain their original functions.

Appointment filtering supplies `scope:title`; use `scope:title.holder` for its
holder. Candidate scoring continues to use the existing `candidate_score`,
investment contribution, sorting, UI, and succession-line implementation.
Source/limit changes do not themselves attach succession laws or enable councils.
The Falen county definition is wired to this API and scores candidates using the
sum of their five main skills. Temporary administrative score values were removed:
the native base value penalizes independent rulers by 1000, while the default
appointment UI hides candidates below -200. This display cutoff does not define
the custom source's eligibility.

Native appointment title resolution can redirect a title held by an independent
ruler to their primary title. In this mod that primary title can be a party title
with player-heir succession, so the title window can show no candidates even when
the county's own candidate calculation succeeds. `use_independent_appointment`
keeps the selected county as the target for native callers, including that UI.
Only definitions that explicitly enable this option change their routing.
Falen's council republic also sets `min_appointment_tier = county`, enabling the
government's county appointment checks. This threshold does not attach laws.

Definitions are keyed by their full names and use fixed-address native trigger
storage. Restart the game after changing definitions; live definition reload is
not supported. Every custom-source rebuild scans all living characters, including
the UI's rebuilds. Runtime performance has not been measured.

## Monthly influence

The extension removes the administrative-mechanic gate from monthly influence
balance calculation for all government mechanics. Existing `monthly_influence`
and `monthly_influence_mult` modifiers can then contribute through the original
calculation, income cache, monthly payment, experience, and level-change handling.
This does not assign an automatic income to every character: the existing formula
and applicable modifiers determine the amount.

Only the eligibility branch at RVA `0x310F3BA` changes (`74 09` to `EB 09`). The
monthly payment path has no additional administrative gate. Administrative
governor/house/alliance bonus qualifications remain intact. No monthly event or
scripted resource grant is added, and no government mechanic or flag is changed.

## Build and offline checks

The build uses Zig 0.17.1's bundled C++ compiler and Windows libraries. There are
no third-party runtime libraries to install. Choose an output directory outside
the mod folder:

```powershell
.\native\candidate_sets\build.cmd "C:\tools\zig\zig.exe" "C:\work\candidate-sets"
& "C:\work\candidate-sets\candidate_sets_tests.exe"
& "C:\work\candidate-sets\candidate_sets_audit.exe" "D:\SteamLibrary\steamapps\common\Crusader Kings III\binaries\ck3.exe"
```

The audit opens the executable as data. It does not start CK3 or install a patch.
The offline tests exercise source-name recognition, character enumeration,
definition-name storage, title-specific filtering, and detour instruction encoding.
Integration tests call the extension's parser, validator, and pool hooks with
fake native helpers. They do not call CK3's native helper functions.

## Launch

The launcher uses CK3's saved mod configuration; it does not select or update a
Paradox playset. Confirm that the user-directory `dlc_load.json` enables the
intended mod and its descriptor points to the working `Falen` folder. Keep
`candidate_sets_launcher.exe` and `candidate_sets.dll` together, then launch:

```powershell
& "C:\work\candidate-sets\candidate_sets_launcher.exe" --game "D:\SteamLibrary\steamapps\common\Crusader Kings III\binaries\ck3.exe"
```

Game arguments can follow a separate `--`, for example `-- -debug_mode`.
The launcher creates its own suspended child, loads the DLL, and waits for
`InitializeCandidateSets` to succeed before resuming the main thread. A failure
terminates only that newly created child. No existing game process is attached.

The DLL verifies the executable's exact hash and the loaded instructions before
writing any patches. Unknown builds are rejected. Addresses are specific to this
profile and must be audited again after an update.

`candidate_sets_launcher.log` and `candidate_sets.log` are written beside the
launcher and DLL. Logs distinguish loading, patch installation, custom-type
parsing, and candidate-source use. Stop using the extension if initialization
fails; a loaded DLL alone does not prove that the new type works.

The first 32 custom-source rebuilds log `Appointment pool` with the title and
holder IDs, source count, living-character checks, native and script-limit passes,
and final count. The first 32 custom appointment script scores log the title/candidate
IDs and the native raw fixed-point score before investment (100000 units per point). These records
distinguish an empty source, eligibility rejection, and low-score UI suppression.
`Independent appointment retains title_id=...` confirms that native title
resolution kept the configured title instead of using its holder's primary title.

Use the ordinary game launcher without this executable to start without native
patches. Remove custom source types and appointment fields from active scripts
before doing so; ordinary CK3 does not understand them.

## Native implementation

The source adds enum value 15 through the existing character-set field reader,
and intercepts the candidate and elector `AddCharacters` specializations. Other
set types call their original functions through trampolines. Custom sets read the
same pointer array as `CLivingCharacterListBuilder` and pass each living character
to the engine's existing `AddOne` helper. The final election-state arrays are
populated by that helper, including the original named source-set ID.

The parser reads its own scalar-text snapshot rather than depending on a new
keyword being registered in CK3's static token registry. The election trampolines
copy 15 bytes of stack-home stores. Appointment pool and validation trampolines
copy 16 and 17 bytes of whole instructions. None of these copied prologues
contains relative branches or RIP-relative instructions.
The appointment-target hook has a separately audited 20-byte prologue. Its
40-byte trampoline rewrites the displaced RIP-relative database load as an
absolute load and then resumes the original function; other registers and the
original stack operations are preserved.

Appointment definitions keep their original object size. A parser-vtable hook
stores the new settings separately by definition name. Limits are parsed with
the native election-set trigger reader and evaluated in native candidate/title
scopes. The final appointment pool hook replaces the source before native scoring;
a conditional validation hook applies custom eligibility consistently. The target
resolver checks the selected title's effective appointment definition before
applying its explicit independence option. All nine
patches are audited before installation and rolled back on installation failure.
