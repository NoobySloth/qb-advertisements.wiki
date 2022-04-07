# Adding your own advert!

**shared/config.lua**<br>
Add your job advertising charge fee here

```lua
Config.NewJobCost = 1000
```
**server/server.lua**<br>
Copy a previous command and edit where I've specified "JOBNAME"

```lua
QBCore.Commands.Add('adJOBNAME', 'Advertise JOBNAME', {{name = 'message', help = 'Enter your advertisement message.'}}, false, function(source, args)
    local Player = QBCore.Functions.GetPlayer(source)
    local balance = Player.Functions.GetMoney("bank")
	local message = table.concat(args, " ")
	if Player.PlayerData.job.name == 'JOBNAME' then
		if balance >= Config.TaxiCost then
			Player.Functions.RemoveMoney("bank", Config.NewJobCost, "JOBNAME Advertisement")
			TriggerClientEvent('qb-announce:client:SendAlert', -1, { type = 'JOBNAME', text = message})
		else
			TriggerClientEvent('QBCore:Notify', source, 'You do not have enough money for this', "error")
		end
	else
		TriggerClientEvent('QBCore:Notify', source, 'You are not JOBNAME', "error")
    end
end)
```
**html/images**<br>
Add your image for the NUI (Recommended size is 540x180)

**html/css/style.css**<br>
Now you need to add the style for the image
```css
.JOBNAME {
    background-image:url("../images/JOBNAME.jpg");
    color: #ffffff;
}
```
