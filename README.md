local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "سكربت تسونامي",
   LoadingTitle = "جاري تشغيل ...",
   LoadingSubtitle = "بواسطة ع",
   ConfigurationSaving = { Enabled = false }
})

local MainTab = Window:CreateTab("قائمة التحكم", 4483362458)

-- متغيرات التحكم
_G.AutoDeposit = false
_G.AutoCombine = false
_G.AutoCollectMoney = false
_G.AutoATM = false

-- 1. وظيفة تجميع الأموال (من 1 إلى 36)
local function startCollectLoop()
    task.spawn(function()
        while _G.AutoCollectMoney do
            for i = 1, 36 do
                if not _G.AutoCollectMoney then break end
                
                local args = {
                    "Collect Money",
                    "{3b02e066-a9c8-42fa-8977-10ae3f3004f3}",
                    tostring(i)
                }
                
                pcall(function()
                    game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("Net"):WaitForChild("RF/Plot.PlotAction"):InvokeServer(unpack(args))
                end)
            end
            
            if _G.AutoCollectMoney then
                Rayfield:Notify({Title = "تنبيه", Content = "تم الانتهاء من دورة التجميع، انتظار 20 ثانية...", Duration = 2})
                task.wait(20)
            end
        end
    end)
end

-- [زر] تجميع الأموال تلقائياً
MainTab:CreateToggle({
   Name = "تجميع الأموال (1-36)",
   CurrentValue = false,
   Flag = "CollectMoneyToggle", 
   Callback = function(Value)
       _G.AutoCollectMoney = Value
       if Value then
           startCollectLoop()
       end
   end,
})

-- 2. وظيفة الـ ATM (التي كانت موجودة سابقاً)
MainTab:CreateToggle({
   Name = "تشغيل الـ ATM تلقائياً",
   CurrentValue = false,
   Flag = "ATMToggle",
   Callback = function(Value)
       _G.AutoATM = Value
       task.spawn(function()
           while _G.AutoATM do
               local args = {
                   "Deposit",
                   workspace:WaitForChild("SpawnMachines"):WaitForChild("ATM")
               }
               pcall(function()
                   game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("Net"):WaitForChild("RF/SpawnMachine.Action"):InvokeServer(unpack(args))
               end)
               task.wait(0.5)
           end
       end)
   end,
})

-- 3. زر الإيداع التلقائي (Arcade)
MainTab:CreateToggle({
   Name = "إيداع تلقائي (Arcade)",
   CurrentValue = false,
   Flag = "DepositToggle", 
   Callback = function(Value)
       _G.AutoDeposit = Value
       task.spawn(function()
           while _G.AutoDeposit do
               local args = {
                   "Deposit",
                   workspace:WaitForChild("SpawnMachines"):WaitForChild("Arcade")
               }
               pcall(function()
                   game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("Net"):WaitForChild("RF/SpawnMachine.Action"):InvokeServer(unpack(args))
               end)
               task.wait(0.5)
           end
       end)
   end,
})

-- 4. زر الدمج التلقائي (Arcade)
MainTab:CreateToggle({
   Name = "دمج تلقائي (Arcade)",
   CurrentValue = false,
   Flag = "CombineToggle", 
   Callback = function(Value)
       _G.AutoCombine = Value
       task.spawn(function()
           while _G.AutoCombine do
               local args = {
                   "Combine",
                   workspace:WaitForChild("SpawnMachines"):WaitForChild("Arcade")
               }
               pcall(function()
                   game:GetService("ReplicatedStorage"):WaitForChild("Packages"):WaitForChild("Net"):WaitForChild("RF/SpawnMachine.Action"):InvokeServer(unpack(args))
               end)
               task.wait(0.5)
           end
       end)
   end,
})

-- زر إيقاف الكل
MainTab:CreateButton({
   Name = "إيقاف جميع العمليات",
   Callback = function()
       _G.AutoDeposit = false
       _G.AutoCombine = false
       _G.AutoCollectMoney = false
       _G.AutoATM = false
       Rayfield:Notify({Title = "الحالة", Content = "تم إيقاف كل شيء", Duration = 3})
   end,
})
