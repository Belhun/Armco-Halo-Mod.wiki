### OVERVIEW
All right so this is a full Breakdown of how armor works and what you need to know to make it.

### Clear Armour
https://pastebin.com/Wgskzqt2
This is the base armor, This armor code will not show anything when you make the item, [this](https://i.imgur.com/c3NcWkl.png) is basically an invisible armor (only the armor is not shown).
To explain the code a little bit, 
```dlc="ARMCO_PMC";``` don't know what this dose but I always leave this as it is.
```author="belhun";``` this just lets anyone who looks at the armor know belhun(me) made it you can change belhun for your name.
```displayName="[ARMCO] test";``` everything in between the Quotation Marks is what is shown, We usually will always put [ARMCO] so our mod stuff is shown at the top of the arsenals then name the armor appropriately so if you where making the armor for Alpha Rifleman then it would be called "[ARMCO] Alpha (Rifleman)" or medical I would "[ARMCO] Alpha (Medical)"

### HiddenSelections 
hiddenSelections[]={
hiddenSelections is all about what bit is being shown on the armor or more so what is not shown on the armor. so for example in the Pastebin about you will see that I have ```"A_Ghillie",``` and ```"A_Base",``` these are the names of each of the pieces on the amour model, and the code above has EVERY piece of armor that is able to be part of the armor. 

### Basic Armour
now the basic armor code looks more like this
https://pastebin.com/YwzHcWLM
in this Pastebin, the armor looks more like [this](https://i.imgur.com/ZAQwMc9.png ). now to add these armor bits to show up is by removing them from the armor bits from hiddenSelections. the bits that have been removed are ```A_Base, A_ChestArmor, A_ShinArmorLeft, A_ShinArmorRight, A_ThighArmorLeft, A_ThighArmorRight ```

when you are removing the armor code to add the armor pieces to the armor your making you have to make sure to remove it from both hiddenSelections. else there is a chance it wont work(am not sure of this tbh)

### Armor Breakdown
This area is for all the options the M52A Armour have in hiddenSelections. Just for a point when doing armor you have to remove the code bit from the hidden selection and it will show it on the amour. so you remove what you want from the hidden selections other than the camo bit
- `A_base` = [front img](https://i.imgur.com/zzgcpmA.png) [back img](https://i.imgur.com/8X1WsjV.png)
- `A_ChestArmor` = [front img](https://i.imgur.com/1aP15da.png)
- `A_Ghillie` = [front img](https://i.imgur.com/cCBL4Qd.png)
- `A_KneesLeft` = [front img](https://i.imgur.com/3v98386.png)
- `A_KneesMarLeft` = [front img](https://i.imgur.com/LQegg9L.png)
- `A_KneesMarRight` = [front img](https://i.imgur.com/HzQR3dX.png)
- `A_KneesRight` = [front img](https://i.imgur.com/Zl4NizT.png)
- `A_ODST` = [front img](https://i.imgur.com/TRFVlkF.png) [back img](https://i.imgur.com/LbsKPwe.png)
- `A_ShinArmorLeft` = [front img](https://i.imgur.com/Lxq6xE4.png)
- `A_ShinArmorRight` = [front img](https://i.imgur.com/6YAhbXE.png)
- `A_TacPad` = [front img](https://i.imgur.com/XdIBmNn.png)
- `A_ThighArmorLeft` = [front img](https://i.imgur.com/JcG9INA.png)
- `A_ThighArmorRight` = [front img](https://i.imgur.com/0Q8m6Db.png)
- `AP_AR` = [front img](https://i.imgur.com/DEyWMdx.png)
- `AP_BR` = [front img](https://i.imgur.com/lRUIRum.png)
- `AP_Canteen` = [front img](https://i.imgur.com/Ja9Ve9Y.png)
- `AP_Frag` = [front img](https://i.imgur.com/oFLG1HE.png)
- `AP_GL` = [front img](https://i.imgur.com/RCWiwyw.png)
- `AP_MGThigh` = [front img](https://i.imgur.com/tUIYOP8.png)
- `AP_Pack` = [front img](https://i.imgur.com/2m1Sfuw.png)
- `AP_Pistol` = [front img](https://i.imgur.com/XgkGVlS.png)
- `AP_Rounds` = [front img](https://i.imgur.com/yPEUGNs.png)
- `AP_SG` = [front img](https://i.imgur.com/6jItLfD.png)
- `AP_SMG` = [front img](https://i.imgur.com/uhTgs9o.png)
- `AP_Smoke` = [front img](https://i.imgur.com/hDr3PaW.png)
- `AP_Sniper` = [front img](https://i.imgur.com/Qbn1UiY.png)
- `AP_Thigh` = [front img](https://i.imgur.com/IzMq23w.png)
- `APO_AR` = [front img](https://i.imgur.com/p3gIuRv.png)
- `APO_BR` = [front img](https://i.imgur.com/uubD8XU.png)
- `APO_Knife` = [front img](https://i.imgur.com/b1Mng5f.png)
- `APO_SMG` = [front img](https://i.imgur.com/KNgPnrX.png)
- `APO_Sniper` = [front img](https://i.imgur.com/Kgq7eJL.png)
- `AS_BaseLeft` = [front img](https://i.imgur.com/1yGCYQA.png)
- `AS_BaseRight` = [front img](https://i.imgur.com/YIhYq02.png)
- `AS_LargeLeft` = [front img](https://i.imgur.com/CNkSjXp.png)
- `AS_LargeRight` = [front img](https://i.imgur.com/ebBO7Sq.png)
- `AS_MediumLeft` = [front img](https://i.imgur.com/GzC9q6s.png)
- `AS_MediumRight` = [front img](https://i.imgur.com/cr13bIL.png)
- `AS_ODSTCQBLeft` = [front img](https://i.imgur.com/gX4Q0BW.png)
- `AS_ODSTCQBRight` = [front img](https://i.imgur.com/uKbtml6.png)
- `AS_ODSTLeft` = [front img](https://i.imgur.com/XRE4IvI.png)
- `AS_ODSTRight` = [front img](https://i.imgur.com/TVz68LX.png)
- `AS_ODSTSniperLeft` = [front img](https://i.imgur.com/54952kF.png)
- `AS_ODSTSniperRight` = [front img](https://imgur.com/aWSi2kc.png)
- `AS_SmallLeft` = [front img](https://i.imgur.com/brXnG04.png)
- `AS_SmallRight` = [front img](https://i.imgur.com/aA5oXJ5.png)
- `CustomKit_Scorch` = [front img](https://i.imgur.com/uHjTO3W.png) [back img](https://i.imgur.com/IUVBpKa.png)