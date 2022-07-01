## FMGS General
```lua
[enum] function FMGS_get_phase()
```
Return the current FMGS phase. Check `FMGS_PHASE_*` constants in `global_constants.lua` for details.

```lua
[bool] function FMGC_get_single_status(i)
```
Return the status of the wanted FMGS. `true` if functional, `false` if not.

```lua
[enum] function FMGS_get_status()
```
Return the current FMGS status. Check `FMGS_MODE_*` constants in `global_constants.lua` for details.

```lua
[int] function FMGS_get_master()
```
Return the current master FMGS (1 or 2).


## Airports / Runways

```lua 
[void] function FMGS_set_apt_dep(name)
```
Set a new departure airport in the active flight plan. It has no effect if AvionicsBay not ready.

```lua 
[void] function FMGS_set_apt_arr(name)
```
Set a new arrival airport in the active flight plan. It has no effect if AvionicsBay not ready.

```lua 
[void] function FMGS_set_apt_alt(name)
```
Set a new alternate airport in the active flight plan. It has no effect if AvionicsBay not ready.

```lua 
[a, b] = function FMGS_dep_get_rwy(ret_temp_if_avail)
```
Return the current runway as `a` the avionics bay object and `b` a boolean saying if it is the sibling runway or not (check the AvionicsBay object format). If `ret_temp_if_avail` is set to `true`, then the function returns the departure runway the temporary flight plan instead of on the active flight plan (if it exists, otherwise the active flight plan).

```lua 
[void] function FMGS_dep_set_rwy(rwy, sibling)
```
Set the active runway in the **temporary** flight plan. It must be passed with AvionicsBay object and sibling boolean.

```lua 
[void] function FMGS_reset_dep_arr_airports()
```
Destroy the temporary flight plan and clean the active one by removing departure and arrival airports (including any set SID or TRANS).

```lua 
[void] function function FMGS_reset_alt_airports()
```
Clean the active f/pln by removing alternate airports.

## F/PLN

```lua 
[void] function FMGS_create_temp_fpln()
```
Create a temporary flight plan by copying it from the active one. If a temporary f/pln already exists, it overwrites it.

```lua 
[void] function FMGS_erase_temp_fpln()
```
Destroy a temporary flight plan. It has no effect on the active one.

```lua 
[void] function FMGS_insert_temp_fpln()
```
Move the temporary f/pln to the active one. The active one is destroyed, as well as the temporary one after the moving.

```lua 
[bool] function FMGS_does_temp_fpln_exist()
```
Return `true` if a temporary f/pln exists, `false` otherwise.

## Procedures

```lua 
function FMGS_dep_get_sid(ret_temp_if_avail)
```

```lua 
function FMGS_dep_set_sid(sid)
```

```lua 
function FMGS_dep_get_trans(ret_temp_if_avail)
```

```lua 
function FMGS_dep_set_trans(trans)
```