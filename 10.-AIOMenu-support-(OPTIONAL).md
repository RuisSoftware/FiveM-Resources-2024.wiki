## Add support for `esx_aiomenu`:

Replace `esx_inventoryhud/client/main.lua`
```
Citizen.CreateThread(
    function()
        while true do
            Citizen.Wait(0)
            if IsControlJustReleased(0, Config.OpenControl) and IsInputDisabled(0) then
                openInventory()
            end
        end
    end
```
    
with: 
```
--[[Citizen.CreateThread(
    function()
        while true do
            Citizen.Wait(0)
            if IsControlJustReleased(0, Config.OpenControl) and IsInputDisabled(0) then
                openInventory()
            end
        end
    end
)--]]
```

Then add to `esx_inventoryhud/__resource.lua`:
```
exports {
	'openInventory'
}
```

And replace in `esx_aiomenu/client/main.lua`:
```
RegisterNUICallback('NUIopenInventory', function()
	exports['es_extended']:openInventory()
end)
```

With:
```
RegisterNUICallback('NUIopenInventory', function()
	exports['esx_inventoryhud']:openInventory()
end)
```
