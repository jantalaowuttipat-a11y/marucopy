-- MaruCopy HUB (Ultra Mini - Logo Toggle)
local P,R,U=game:GetService("Players"),game:GetService("RunService"),game:GetService("UserInputService")
local lp=P.LocalPlayer; local g=lp:WaitForChild("PlayerGui")
local LOGO="rbxassetid://ใส่เลขIDของรูปที่นี่" -- อัปโหลด 1000011218_2.jpg บน Roblox แล้วนำเลขมาใส่

if g:FindFirstChild("MaruU") then g.MaruU:Destroy() end
local fly,nc,sp,bv,bg=false,false,55
local sg=Instance.new("ScreenGui",g); sg.Name="MaruU"; sg.ResetOnSpawn=false

local function drag(o,h,fn)
	local d,m,s,p=false,false
	h.InputBegan:Connect(function(i) if i.UserInputType.Name:find("Touch") or i.UserInputType==Enum.UserInputType.MouseButton1 then d,m,s,p=true,false,i.Position,o.Position; i.Changed:Connect(function() if i.UserInputState==Enum.UserInputState.End then d=false end end) end end)
	U.InputChanged:Connect(function(i) if d and (i.UserInputType.Name:find("Touch") or i.UserInputType==Enum.UserInputType.MouseMovement) then local delta=i.Position-s; if delta.Magnitude>8 then m=true end; o.Position=UDim2.new(p.X.Scale,p.X.Offset+delta.X,p.Y.Scale,p.Y.Offset+delta.Y) end end)
	if fn then h.MouseButton1Click:Connect(function() if not m then fn() end end) end
end

-- ปุ่มเปิด/ปิดเป็นรูปโลโก้ (ลากได้)
local tb=Instance.new("ImageButton",sg)
tb.Size=UDim2.fromOffset(52,52); tb.Position=UDim2.new(0,10,0.5,-130)
tb.BackgroundColor3=Color3.fromRGB(16,23,38); tb.Image=LOGO; tb.ScaleType=Enum.ScaleType.Fit
Instance.new("UICorner",tb).CornerRadius=UDim.new(0,12)
local tbStroke=Instance.new("UIStroke",tb); tbStroke.Color=Color3.fromRGB(56,189,248); tbStroke.Thickness=2

local w=Instance.new("Frame",sg); w.Size=UDim2.fromOffset(220,165); w.Position=UDim2.new(0.5,-110,0.5,-82); w.BackgroundColor3=Color3.fromRGB(10,14,23); Instance.new("UICorner",w); Instance.new("UIStroke",w).Color=Color3.fromRGB(37,99,235)
local top=Instance.new("Frame",w); top.Size=UDim2.new(1,0,0,34); top.BackgroundColor3=Color3.fromRGB(16,23,38); Instance.new("UICorner",top)
local img=Instance.new("ImageLabel",top); img.Size=UDim2.fromOffset(22,22); img.Position=UDim2.fromOffset(6,6); img.BackgroundTransparency=1; img.Image=LOGO; img.ScaleType=Enum.ScaleType.Fit
local tl=Instance.new("TextLabel",top); tl.Size=UDim2.new(1,-34,1,0); tl.Position=UDim2.fromOffset(32,0); tl.BackgroundTransparency=1; tl.Text="MaruCopy HUB"; tl.TextXAlignment=0; tl.TextColor3=Color3.new(1,1,1); tl.Font=Enum.Font.GothamBold; tl.TextSize=13

local function btn(t,y,f) local b=Instance.new("TextButton",w); b.Size=UDim2.new(1,-16,0,34); b.Position=UDim2.fromOffset(8,y); b.BackgroundColor3=Color3.fromRGB(22,32,52); b.TextColor3=Color3.new(1,1,1); b.Font=Enum.Font.GothamBold; b.TextSize=12; b.Text=t; Instance.new("UICorner",b); b.MouseButton1Click:Connect(function() f(b) end); return b end
local function setFly(v) fly=v; local r=lp.Character and lp.Character:FindFirstChild("HumanoidRootPart"); local h=lp.Character and lp.Character:FindFirstChildOfClass("Humanoid"); if bv then bv:Destroy() end; if bg then bg:Destroy() end; if h then h.PlatformStand=v end; if v and r then bv=Instance.new("BodyVelocity",r); bv.MaxForce=Vector3.one*1e5; bg=Instance.new("BodyGyro",r); bg.MaxTorque=Vector3.one*1e5; bg.P=1e4 end end
btn("Fly : OFF",42,function(b) setFly(not fly); b.Text=fly and "Fly : ON" or "Fly : OFF"; b.BackgroundColor3=fly and Color3.fromRGB(2,132,199) or Color3.fromRGB(22,32,52) end)
btn("Noclip : OFF",82,function(b) nc=not nc; b.Text=nc and "Noclip : ON" or "Noclip : OFF"; b.BackgroundColor3=nc and Color3.fromRGB(2,132,199) or Color3.fromRGB(22,32,52) end)
btn("Speed : 55 (+10)",122,function(b) sp=sp>=150 and 25 or sp+10; b.Text="Speed : "..sp.." (+10)" end)

R.RenderStepped:Connect(function()
	local c=lp.Character; local r=c and c:FindFirstChild("HumanoidRootPart"); local h=c and c:FindFirstChildOfClass("Humanoid"); local cam=workspace.CurrentCamera
	if fly and r and h and bv and bg then local md,lk=h.MoveDirection,cam.CFrame.LookVector; bv.Velocity=md.Magnitude>0 and (md+Vector3.new(0,lk.Y*math.clamp(md:Dot(Vector3.new(lk.X,0,lk.Z).Unit),-1,1),0)).Unit*sp or Vector3.zero; bg.CFrame=CFrame.lookAt(r.Position,r.Position+lk) end
	if nc and c then for _,p in ipairs(c:GetDescendants()) do if p:IsA("BasePart") then p.CanCollide=false end end end
end)

local function vis(v) w.Visible=v; tbStroke.Color=v and Color3.fromRGB(56,189,248) or Color3.fromRGB(71,85,105) end
drag(tb,tb,function() vis(not w.Visible) end); drag(w,top)
U.InputBegan:Connect(function(i,gp) if not gp and i.KeyCode==Enum.KeyCode.RightShift then vis(not w.Visible) end end)
