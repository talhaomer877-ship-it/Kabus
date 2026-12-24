-- Roblox Görsel + Takip + Hız + Fling + Bypass
-- Mobil öncelikli, animasyonlu GUI, güçlü koruma

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local Lighting = game:GetService("Lighting")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- ==================== AYARLAR ====================
local A = {
    -- Görsel
    GorselAcik = true,
    Kutu = true,
    Isim = true,
    Can = true,
    Mesafe = true,
    TakimFiltre = false,
    GorselRenk = Color3.fromRGB(0, 255, 140),
    MaxMesafeG = 2500,

    -- Takip
    TakipAcik = false,
    TakipBasili = false,
    FOV = 145,
    FOVGoster = true,
    Smooth = 0.14,
    TakimFiltreT = true,
    Gorunurluk = true,
    HedefParca = "Head",
    MaxMesafeT = 950,

    -- Hız
    HizAcik = false,
    HizDeger = 28,

    -- Fling
    FlingAcik = false,
    FlingGuc = 180,

    -- Bypass
    BypassAcik = true,
}

local Baglantilar = {}
local Cizimler = {}
local GorSelVeri = {}
local FOVCember = nil
local GUI, Ana, Blur = nil, nil, nil
local Surukle, SurukleBas, SurukleOff = false, nil, Vector2.zero
local OrijinalWalkSpeed = 16

-- ==================== TEMİZLE ====================
local function Temizle()
    for _, b in pairs(Baglantilar) do
        pcall(function() if typeof(b) == "RBXScriptConnection" then b:Disconnect() end end)
    end
    table.clear(Baglantilar)
    for _, c in pairs(Cizimler) do
        pcall(function() if c and c.Remove then c:Remove() end end)
    end
    table.clear(Cizimler)
    table.clear(GorSelVeri)
    if FOVCember then pcall(function() FOVCember:Remove() end) FOVCember = nil end
    if Blur then pcall(function() Blur:Destroy() end) Blur = nil end
    if GUI then pcall(function() GUI:Destroy() end) GUI = nil end
    pcall(function()
        if LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid") then
            LocalPlayer.Character:FindFirstChildOfClass("Humanoid").WalkSpeed = OrijinalWalkSpeed
        end
    end)
end

-- ==================== DRAWING ====================
local function Ciz(tip)
    local ok, o = pcall(Drawing.new, tip)
    if ok and o then table.insert(Cizimler, o) return o end
    return nil
end

local function Ekrana(pos)
    local ok, v, on = pcall(function() return Camera:WorldToViewportPoint(pos) end)
    if ok then return Vector2.new(v.X, v.Y), on, v.Z end
    return Vector2.zero, false, 0
end

local function AyniTakim(p)
    return LocalPlayer.Team and p.Team == LocalPlayer.Team
end

local function GorunurMu(parca)
    if not parca then return false end
    local ok, hit = pcall(function()
        local orijin = Camera.CFrame.Position
        local yon = parca.Position - orijin
        local pr = RaycastParams.new()
        pr.FilterDescendantsInstances = {LocalPlayer.Character}
        pr.FilterType = Enum.RaycastFilterType.Exclude
        local r = workspace:Raycast(orijin, yon, pr)
        return not r or r.Instance:IsDescendantOf(parca.Parent)
    end)
    return ok and hit
end

-- ==================== GÖRSEL SİSTEM ====================
local function GorSelOlustur(p)
    if GorSelVeri[p] then return end
    local v = {
        Kutu = Ciz("Square"),
        Isim = Ciz("Text"),
        CanArka = Ciz("Square"),
        CanOn = Ciz("Square"),
        Mesafe = Ciz("Text"),
    }
    if v.Kutu then
        v.Kutu.Thickness = 1.6
        v.Kutu.Filled = false
        v.Kutu.Color = A.GorselRenk
        v.Kutu.Visible = false
    end
    if v.Isim then
        v.Isim.Size = 13
        v.Isim.Center = true
        v.Isim.Outline = true
        v.Isim.Color = Color3.new(1,1,1)
        v.Isim.Visible = false
    end
    if v.CanArka then
        v.CanArka.Filled = true
        v.CanArka.Color = Color3.fromRGB(25,25,25)
        v.CanArka.Visible = false
    end
    if v.CanOn then
        v.CanOn.Filled = true
        v.CanOn.Visible = false
    end
    if v.Mesafe then
        v.Mesafe.Size = 12
        v.Mesafe.Center = true
        v.Mesafe.Outline = true
        v.Mesafe.Color = Color3.fromRGB(190,190,190)
        v.Mesafe.Visible = false
    end
    GorSelVeri[p] = v
end

local function GorSelSil(p)
    local v = GorSelVeri[p]
    if not v then return end
    for _, c in pairs(v) do pcall(function() if c and c.Remove then c:Remove() end end) end
    GorSelVeri[p] = nil
end

local function GorSelGuncelle()
    if not A.GorselAcik then
        for _, v in pairs(GorSelVeri) do
            for _, c in pairs(v) do if c then c.Visible = false end end
        end
        return
    end
    for p, v in pairs(GorSelVeri) do
        local char = p.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local root = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("UpperTorso"))
        if not char or not hum or not root or hum.Health <= 0 then
            for _, c in pairs(v) do if c then c.Visible = false end end
            continue
        end
        if A.TakimFiltre and AyniTakim(p) then
            for _, c in pairs(v) do if c then c.Visible = false end end
            continue
        end
        local dist = (root.Position - Camera.CFrame.Position).Magnitude
        if dist > A.MaxMesafeG then
            for _, c in pairs(v) do if c then c.Visible = false end end
            continue
        end
        local head = char:FindFirstChild("Head")
        local headP = head and head.Position or root.Position + Vector3.new(0,1.5,0)
        local footP = root.Position - Vector3.new(0,3,0)
        local hE, hOn = Ekrana(headP)
        local fE, fOn = Ekrana(footP)
        local rE = Ekrana(root.Position)
        if not (hOn or fOn) then
            for _, c in pairs(v) do if c then c.Visible = false end end
            continue
        end
        local h = math.abs(hE.Y - fE.Y)
        local w = h * 0.62
        local pos = Vector2.new(rE.X - w/2, hE.Y)

        if A.Kutu and v.Kutu then
            v.Kutu.Size = Vector2.new(w, h)
            v.Kutu.Position = pos
            v.Kutu.Color = A.GorselRenk
            v.Kutu.Visible = true
        elseif v.Kutu then v.Kutu.Visible = false end

        if A.Isim and v.Isim then
            v.Isim.Text = p.DisplayName or p.Name
            v.Isim.Position = Vector2.new(rE.X, hE.Y - 17)
            v.Isim.Visible = true
        elseif v.Isim then v.Isim.Visible = false end

        if A.Can and v.CanArka and v.CanOn then
            local yuzde = math.clamp(hum.Health / hum.MaxHealth, 0, 1)
            v.CanArka.Size = Vector2.new(3, h)
            v.CanArka.Position = Vector2.new(pos.X - 6, pos.Y)
            v.CanArka.Visible = true
            v.CanOn.Size = Vector2.new(3, h * yuzde)
            v.CanOn.Position = Vector2.new(pos.X - 6, pos.Y + h * (1 - yuzde))
            v.CanOn.Color = Color3.fromRGB(255*(1-yuzde), 255*yuzde, 50)
            v.CanOn.Visible = true
        else
            if v.CanArka then v.CanArka.Visible = false end
            if v.CanOn then v.CanOn.Visible = false end
        end

        if A.Mesafe and v.Mesafe then
            v.Mesafe.Text = math.floor(dist) .. "m"
            v.Mesafe.Position = Vector2.new(rE.X, fE.Y + 5)
            v.Mesafe.Visible = true
        elseif v.Mesafe then v.Mesafe.Visible = false end
    end
end

-- ==================== TAKİP SİSTEMİ ====================
local function EnIyiHedef()
    local best, enKisa = nil, A.FOV
    for _, p in ipairs(Players:GetPlayers()) do
        if p == LocalPlayer then continue end
        if A.TakimFiltreT and AyniTakim(p) then continue end
        local char = p.Character
        if not char then continue end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hum or hum.Health <= 0 then continue end
        local parca = char:FindFirstChild(A.HedefParca) or char:FindFirstChild("HumanoidRootPart")
        if not parca then continue end
        local dist = (parca.Position - Camera.CFrame.Position).Magnitude
        if dist > A.MaxMesafeT then continue end
        if A.Gorunurluk and not GorunurMu(parca) then continue end
        local ep, on = Ekrana(parca.Position)
        if not on then continue end
        local merkez = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
        local fark = (ep - merkez).Magnitude
        if fark < enKisa then enKisa = fark best = parca end
    end
    return best
end

local function TakipCalistir()
    if not A.TakipAcik or not A.TakipBasili then return end
    local hedef = EnIyiHedef()
    if not hedef then return end
    local hedefCF = CFrame.new(Camera.CFrame.Position, hedef.Position)
    Camera.CFrame = Camera.CFrame:Lerp(hedefCF, math.clamp(A.Smooth, 0.02, 1))
end

local function FOVGuncelle()
    if not FOVCember then
        FOVCember = Ciz("Circle")
        if FOVCember then
            FOVCember.Thickness = 1.4
            FOVCember.Filled = false
            FOVCember.NumSides = 64
        end
    end
    if FOVCember then
        FOVCember.Visible = A.FOVGoster and A.TakipAcik
        FOVCember.Radius = A.FOV
        FOVCember.Position = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
        FOVCember.Color = Color3.fromRGB(255, 55, 55)
    end
end

-- ==================== HIZ ====================
local function HizUygula()
    pcall(function()
        local char = LocalPlayer.Character
        if not char then return end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not hum then return end
        if A.HizAcik then
            hum.WalkSpeed = A.HizDeger
        else
            hum.WalkSpeed = OrijinalWalkSpeed
        end
    end)
end

-- ==================== FLING ====================
local function FlingYap(hedefPlr)
    if not hedefPlr or not hedefPlr.Character then return end
    local root = hedefPlr.Character:FindFirstChild("HumanoidRootPart")
    if not root then return end
    pcall(function()
        local bv = Instance.new("BodyVelocity")
        bv.Velocity = Vector3.new(math.random(-A.FlingGuc, A.FlingGuc), A.FlingGuc * 1.4, math.random(-A.FlingGuc, A.FlingGuc))
        bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
        bv.Parent = root
        task.delay(0.35, function() pcall(function() bv:Destroy() end) end)
    end)
end

local function FlingEnYakin()
    local enYakin, enDist = nil, 40
    for _, p in ipairs(Players:GetPlayers()) do
        if p == LocalPlayer then continue end
        local char = p.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if root and myRoot then
            local d = (root.Position - myRoot.Position).Magnitude
            if d < enDist then enDist = d enYakin = p end
        end
    end
    if enYakin then FlingYap(enYakin) end
end

-- ==================== GÜÇLÜ BYPASS ====================
local function BypassKur()
    if not A.BypassAcik then return end

    -- Kick / Ban koruması
    pcall(function()
        local mt = getrawmetatable(game)
        local old = mt.__namecall
        setreadonly(mt, false)
        mt.__namecall = newcclosure(function(self, ...)
            local method = getnamecallmethod()
            if method == "Kick" or method == "kick" then
                return nil
            end
            if method == "FireServer" or method == "InvokeServer" then
                local args = {...}
                local name = tostring(self.Name):lower()
                if name:find("kick") or name:find("ban") or name:find("detect") or name:find("anticheat") or name:find("report") then
                    return nil
                end
            end
            return old(self, ...)
        end)
        setreadonly(mt, true)
    end)

    -- LocalPlayer kick koruması
    pcall(function()
        local oldKick = LocalPlayer.Kick
        LocalPlayer.Kick = function() end
    end)

    -- Character kaldırma koruması
    pcall(function()
        LocalPlayer.CharacterRemoving:Connect(function()
            task.wait(0.1)
            if not LocalPlayer.Character then
                pcall(function() LocalPlayer:LoadCharacter() end)
            end
        end)
    end)

    -- WalkSpeed / JumpPower koruması
    table.insert(Baglantilar, RunService.Heartbeat:Connect(function()
        pcall(function()
            local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            if hum and A.HizAcik then
                if hum.WalkSpeed \~= A.HizDeger then
                    hum.WalkSpeed = A.HizDeger
                end
            end
        end)
    end))

    -- CoreGui koruması (basit)
    pcall(function()
        if syn and syn.protect_gui then
            -- executor destekliyorsa
        end
    end)
end

-- ==================== GUI (Animasyonlu) ====================
local function Tween(obj, prop, sure)
    local t = TweenService:Create(obj, TweenInfo.new(sure, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), prop)
    t:Play()
    return t
end

local function GUIOlustur()
    if GUI then pcall(function() GUI:Destroy() end) end

    -- Blur efekti
    Blur = Instance.new("BlurEffect")
    Blur.Size = 0
    Blur.Parent = Lighting
    Tween(Blur, {Size = 12}, 0.45)

    GUI = Instance.new("ScreenGui")
    GUI.Name = "VoidPanel"
    GUI.ResetOnSpawn = false
    GUI.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    GUI.IgnoreGuiInset = true
    pcall(function() GUI.Parent = CoreGui end)
    if not GUI.Parent then GUI.Parent = LocalPlayer:WaitForChild("PlayerGui") end

    -- Ana çerçeve (popup animasyon)
    Ana = Instance.new("Frame")
    Ana.Size = UDim2.new(0, 0, 0, 0)
    Ana.Position = UDim2.new(0.5, 0, 0.5, 0)
    Ana.AnchorPoint = Vector2.new(0.5, 0.5)
    Ana.BackgroundColor3 = Color3.fromRGB(14, 14, 18)
    Ana.BorderSizePixel = 0
    Ana.Parent = GUI

    local korner = Instance.new("UICorner")
    korner.CornerRadius = UDim.new(0, 14)
    korner.Parent = Ana

    local stroke = Instance.new("UIStroke")
    stroke.Color = Color3.fromRGB(0, 255, 150)
    stroke.Thickness = 1.8
    stroke.Transparency = 0.3
    stroke.Parent = Ana

    -- Açılış animasyonu
    Tween(Ana, {Size = UDim2.new(0, 300, 0, 460), Position = UDim2.new(0.5, 0, 0.5, 0)}, 0.55)

    -- Başlık
    local Baslik = Instance.new("Frame")
    Baslik.Size = UDim2.new(1, 0, 0, 46)
    Baslik.BackgroundColor3 = Color3.fromRGB(10, 10, 14)
    Baslik.BorderSizePixel = 0
    Baslik.Parent = Ana

    local bk = Instance.new("UICorner")
    bk.CornerRadius = UDim.new(0, 14)
    bk.Parent = Baslik

    local BaslikYazi = Instance.new("TextLabel")
    BaslikYazi.Size = UDim2.new(1, -50, 1, 0)
    BaslikYazi.Position = UDim2.new(0, 16, 0, 0)
    BaslikYazi.BackgroundTransparency = 1
    BaslikYazi.Text = "VOID PANEL"
    BaslikYazi.TextColor3 = Color3.fromRGB(0, 255, 150)
    BaslikYazi.Font = Enum.Font.GothamBlack
    BaslikYazi.TextSize = 17
    BaslikYazi.TextXAlignment = Enum.TextXAlignment.Left
    BaslikYazi.Parent = Baslik

    local Kapat = Instance.new("TextButton")
    Kapat.Size = UDim2.new(0, 38, 0, 38)
    Kapat.Position = UDim2.new(1, -42, 0, 4)
    Kapat.BackgroundColor3 = Color3.fromRGB(35, 35, 42)
    Kapat.Text = "✕"
    Kapat.TextColor3 = Color3.fromRGB(255, 70, 70)
    Kapat.Font = Enum.Font.GothamBold
    Kapat.TextSize = 16
    Kapat.Parent = Baslik
    local kk = Instance.new("UICorner")
    kk.CornerRadius = UDim.new(0, 8)
    kk.Parent = Kapat

    Kapat.MouseButton1Click:Connect(function()
        Tween(Blur, {Size = 0}, 0.3)
        local t = Tween(Ana, {Size = UDim2.new(0, 0, 0, 0)}, 0.35)
        t.Completed:Wait()
        Temizle()
    end)

    -- Sürükleme
    Baslik.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            Surukle = true
            SurukleBas = i.Position
            SurukleOff = Vector2.new(Ana.Position.X.Offset, Ana.Position.Y.Offset)
        end
    end)
    Baslik.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            Surukle = false
        end
    end)
    table.insert(Baglantilar, UserInputService.InputChanged:Connect(function(i)
        if Surukle and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - SurukleBas
            Ana.Position = UDim2.new(0.5, SurukleOff.X + d.X, 0.5, SurukleOff.Y + d.Y)
        end
    end))

    -- Scroll
    local Scroll = Instance.new("ScrollingFrame")
    Scroll.Size = UDim2.new(1, -14, 1, -56)
    Scroll.Position = UDim2.new(0, 7, 0, 50)
    Scroll.BackgroundTransparency = 1
    Scroll.BorderSizePixel = 0
    Scroll.ScrollBarThickness = 3
    Scroll.ScrollBarImageColor3 = Color3.fromRGB(0, 220, 130)
    Scroll.CanvasSize = UDim2.new(0, 0, 0, 680)
    Scroll.Parent = Ana

    local list = Instance.new("UIListLayout")
    list.Padding = UDim.new(0, 7)
    list.SortOrder = Enum.SortOrder.LayoutOrder
    list.Parent = Scroll

    -- Yardımcılar
    local function BaslikEkle(txt, order)
        local l = Instance.new("TextLabel")
        l.Size = UDim2.new(1, 0, 0, 26)
        l.BackgroundTransparency = 1
        l.Text = txt
        l.TextColor3 = Color3.fromRGB(0, 230, 140)
        l.Font = Enum.Font.GothamBold
        l.TextSize = 13
        l.TextXAlignment = Enum.TextXAlignment.Left
        l.LayoutOrder = order
        l.Parent = Scroll
    end

    local function Toggle(txt, deger, cb, order)
        local f = Instance.new("Frame")
        f.Size = UDim2.new(1, 0, 0, 42)
        f.BackgroundColor3 = Color3.fromRGB(24, 24, 30)
        f.BorderSizePixel = 0
        f.LayoutOrder = order
        f.Parent = Scroll
        local c = Instance.new("UICorner")
        c.CornerRadius = UDim.new(0, 9)
        c.Parent = f

        local l = Instance.new("TextLabel")
        l.Size = UDim2.new(1, -70, 1, 0)
        l.Position = UDim2.new(0, 12, 0, 0)
        l.BackgroundTransparency = 1
        l.Text = txt
        l.TextColor3 = Color3.fromRGB(235, 235, 235)
        l.Font = Enum.Font.Gotham
        l.TextSize = 13
        l.TextXAlignment = Enum.TextXAlignment.Left
        l.Parent = f

        local b = Instance.new("TextButton")
        b.Size = UDim2.new(0, 54, 0, 28)
        b.Position = UDim2.new(1, -62, 0.5, -14)
        b.BackgroundColor3 = deger and Color3.fromRGB(0, 190, 110) or Color3.fromRGB(55, 55, 65)
        b.Text = deger and "AÇIK" or "KAPALI"
        b.TextColor3 = Color3.new(1,1,1)
        b.Font = Enum.Font.GothamBold
        b.TextSize = 11
        b.Parent = f
        local bc = Instance.new("UICorner")
        bc.CornerRadius = UDim.new(0, 7)
        bc.Parent = b

        local d = deger
        b.MouseButton1Click:Connect(function()
            d = not d
            Tween(b, {BackgroundColor3 = d and Color3.fromRGB(0, 190, 110) or Color3.fromRGB(55, 55, 65)}, 0.2)
            b.Text = d and "AÇIK" or "KAPALI"
            cb(d)
        end)
    end

    local function Slider(txt, min, max, deger, cb, order)
        local f = Instance.new("Frame")
        f.Size = UDim2.new(1, 0, 0, 56)
        f.BackgroundColor3 = Color3.fromRGB(24, 24, 30)
        f.BorderSizePixel = 0
        f.LayoutOrder = order
        f.Parent = Scroll
        local c = Instance.new("UICorner")
        c.CornerRadius = UDim.new(0, 9)
        c.Parent = f

        local l = Instance.new("TextLabel")
        l.Size = UDim2.new(1, -16, 0, 22)
        l.Position = UDim2.new(0, 12, 0, 4)
        l.BackgroundTransparency = 1
        l.Text = txt .. ": " .. tostring(deger)
        l.TextColor3 = Color3.fromRGB(235, 235, 235)
        l.Font = Enum.Font.Gotham
        l.TextSize = 13
        l.TextXAlignment = Enum.TextXAlignment.Left
        l.Parent = f

        local bar = Instance.new("Frame")
        bar.Size = UDim2.new(1, -24, 0, 9)
        bar.Position = UDim2.new(0, 12, 0, 34)
        bar.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
        bar.BorderSizePixel = 0
        bar.Parent = f
        local bc = Instance.new("UICorner")
        bc.CornerRadius = UDim.new(0, 4)
        bc.Parent = bar

        local fill = Instance.new("Frame")
        fill.Size = UDim2.new((deger-min)/(max-min), 0, 1, 0)
        fill.BackgroundColor3 = Color3.fromRGB(0, 210, 130)
        fill.BorderSizePixel = 0
        fill.Parent = bar
        local fc = Instance.new("UICorner")
        fc.CornerRadius = UDim.new(0, 4)
        fc.Parent = fill

        local sur = false
        local function guncelle(x)
            local r = math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
            local v = math.floor(min + (max-min)*r)
            fill.Size = UDim2.new(r, 0, 1, 0)
            l.Text = txt .. ": " .. tostring(v)
            cb(v)
        end
        bar.InputBegan:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
                sur = true guncelle(i.Position.X)
            end
        end)
        bar.InputEnded:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then sur = false end
        end)
        table.insert(Baglantilar, UserInputService.InputChanged:Connect(function(i)
            if sur and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
                guncelle(i.Position.X)
            end
        end))
    end

    -- İçerikBaslikEkle("— GÖRSEL SİSTEM —", 1)
    Toggle("Görsel İşaretleme", A.GorselAcik, function(v) A.GorselAcik = v end, 2)
    Toggle("Kutu", A.Kutu, function(v) A.Kutu = v end, 3)
    Toggle("İsim", A.Isim, function(v) A.Isim = v end, 4)
    Toggle("Can Barı", A.Can, function(v) A.Can = v end, 5)
    Toggle("Mesafe", A.Mesafe, function(v) A.Mesafe = v end, 6)
    Toggle("Takım Filtresi", A.TakimFiltre, function(v) A.TakimFiltre = v end, 7)

    BaslikEkle("— TAKİP SİSTEMİ —", 10)
    Toggle("Takip Aktif", A.TakipAcik, function(v) A.TakipAcik = v end, 11)
    Toggle("FOV Göster", A.FOVGoster, function(v) A.FOVGoster = v end, 12)
    Toggle("Takım Filtresi (Takip)", A.TakimFiltreT, function(v) A.TakimFiltreT = v end, 13)
    Toggle("Görünürlük Kontrol", A.Gorunurluk, function(v) A.Gorunurluk = v end, 14)
    Slider("FOV", 40, 400, A.FOV, function(v) A.FOV = v end, 15)
    Slider("Yumuşaklık", 1, 40, math.floor(A.Smooth*100), function(v) A.Smooth = v/100 end, 16)

    BaslikEkle("— HAREKET —", 20)
    Toggle("Hız Artırıcı", A.HizAcik, function(v) A.HizAcik = v HizUygula() end, 21)
    Slider("Hız Değeri", 16, 120, A.HizDeger, function(v) A.HizDeger = v if A.HizAcik then HizUygula() end end, 22)

    BaslikEkle("— FLING —", 25)
    Toggle("Fling Aktif", A.FlingAcik, function(v) A.FlingAcik = v end, 26)
    Slider("Fling Gücü", 50, 400, A.FlingGuc, function(v) A.FlingGuc = v end, 27)

    local flingBtn = Instance.new("TextButton")
    flingBtn.Size = UDim2.new(1, 0, 0, 40)
    flingBtn.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
    flingBtn.Text = "EN YAKINI FLINGLE"
    flingBtn.TextColor3 = Color3.new(1,1,1)
    flingBtn.Font = Enum.Font.GothamBold
    flingBtn.TextSize = 13
    flingBtn.LayoutOrder = 28
    flingBtn.Parent = Scroll
    local fbc = Instance.new("UICorner")
    fbc.CornerRadius = UDim.new(0, 9)
    fbc.Parent = flingBtn
    flingBtn.MouseButton1Click:Connect(function()
        if A.FlingAcik then FlingEnYakin() end
    end)

    BaslikEkle("— KORUMA —", 30)
    Toggle("Güçlü Bypass", A.BypassAcik, function(v) A.BypassAcik = v if v then BypassKur() end end, 31)

    local bilgi = Instance.new("TextLabel")
    bilgi.Size = UDim2.new(1, 0, 0, 40)
    bilgi.BackgroundTransparency = 1
    bilgi.Text = "Takip için sağ tık / ekrana basılı tut"
    bilgi.TextColor3 = Color3.fromRGB(130, 130, 140)
    bilgi.Font = Enum.Font.Gotham
    bilgi.TextSize = 11
    bilgi.LayoutOrder = 35
    bilgi.Parent = Scroll
end

-- ==================== GİRİŞ ====================
local function Giris()
    table.insert(Baglantilar, UserInputService.InputBegan:Connect(function(i, gp)
        if gp then return end
        if i.UserInputType == Enum.UserInputType.MouseButton2 or i.UserInputType == Enum.UserInputType.Touch then
            A.TakipBasili = true
        end
    end))
    table.insert(Baglantilar, UserInputService.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton2 or i.UserInputType == Enum.UserInputType.Touch then
            A.TakipBasili = false
        end
    end))
end

-- ==================== OYUNCU ====================
local function OyuncuEkle(p)
    if p == LocalPlayer then return end
    GorSelOlustur(p)
    table.insert(Baglantilar, p.CharacterAdded:Connect(function()
        task.wait(0.4)
        GorSelOlustur(p)
    end))
end

-- ==================== BAŞLAT ====================
local function Baslat()
    Temizle()
    GUIOlustur()
    Giris()
    BypassKur()

    for _, p in ipairs(Players:GetPlayers()) do OyuncuEkle(p) end
    table.insert(Baglantilar, Players.PlayerAdded:Connect(OyuncuEkle))
    table.insert(Baglantilar, Players.PlayerRemoving:Connect(GorSelSil))

    table.insert(Baglantilar, LocalPlayer.CharacterAdded:Connect(function(char)
        task.wait(0.3)
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then OrijinalWalkSpeed = hum.WalkSpeed end
        if A.HizAcik then HizUygula() end
    end))

    table.insert(Baglantilar, RunService.RenderStepped:Connect(function()
        GorSelGuncelle()
        FOVGuncelle()
        TakipCalistir()
        if A.HizAcik then HizUygula() end
    end))
end

Baslat()
