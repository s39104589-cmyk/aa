local Config = {}
local Chat = {}
local math_abs, math_floor, math_ceil = math.abs, math.floor, math.ceil
local string_match = string.match
local math_max, math_min = math.max, math.min
local math_sin, math_cos, math_random = math.sin, math.cos, math.random
local math_atan2 = math.atan2
local math_sqrt = math.sqrt
if type(math_atan2) ~= "function" then
    math_atan2 = function(y, x)
        if x > 0 then
            return math.atan(y / x)
        elseif x < 0 then
            if y >= 0 then
                return math.atan(y / x) + math.pi
            end
            return math.atan(y / x) - math.pi
        elseif y > 0 then
            return math.pi * 0.5
        elseif y < 0 then
            return -math.pi * 0.5
        end
        return 0
    end
end
local string_format, string_lower, string_gsub, string_find, string_sub = string.format, string.lower, string.gsub, string.find, string.sub

local Guard = { tripped = false, reason = "", tick = 0 }
do
    local gType, gPairs, gPcall, gRawget = type, pairs, pcall, rawget
    local gLower = string.lower
    local crit = {}
    local function cap(name, fn) if gType(fn) == "function" then crit[name] = fn end end
    cap("print", print)
    cap("pcall", pcall)
    cap("tostring", tostring)
    do
        local c = gRawget(_G, "client")
        if gType(c) == "table" then cap("client.set_event_callback", c.set_event_callback) end
        local e = gRawget(_G, "events")
        if gType(e) == "table" then cap("events.on_tick", e.on_tick) end
        local g = gRawget(_G, "game")
        if gType(g) == "table" then cap("game.HttpGet", g.HttpGet) end
    end
    local gEnv = _G
    if gType(getfenv) == "function" then
        local okE, e = gPcall(getfenv)
        if okE and gType(e) == "table" then gEnv = e end
    end
    local env0 = {}
    if gType(gEnv) == "table" then
        for k in gPairs(gEnv) do if gType(k) == "string" then env0[k] = true end end
    end
    local SUS = { "dump", "spy", "sniff", "envlog", "hooklog", "intercept",
        "grabber", "stealer", "decompil", "bytecode", "getgenvlog" }
    function Guard.scan()
        if Guard.tripped then return Guard.reason end
        local cur = { print = print, pcall = pcall, tostring = tostring }
        for name, fn in gPairs(crit) do
            local now = cur[name]
            if now == nil and name == "client.set_event_callback" then
                local c = gRawget(_G, "client"); now = gType(c) == "table" and c.set_event_callback or nil
            elseif now == nil and name == "events.on_tick" then
                local e = gRawget(_G, "events"); now = gType(e) == "table" and e.on_tick or nil
            elseif now == nil and name == "game.HttpGet" then
                local g = gRawget(_G, "game"); now = gType(g) == "table" and g.HttpGet or nil
            end
            if now ~= nil and now ~= fn then return "hooked:" .. name end
        end
        if gType(gEnv) == "table" then
            for k in gPairs(gEnv) do
                if gType(k) == "string" and not env0[k] then
                    local lk = gLower(k)
                    for i = 1, #SUS do
                        if lk:find(SUS[i], 1, true) then return "env:" .. k end
                    end
                end
            end
        end
        return nil
    end
    function Guard.seal(t)
        if gType(t) == "table" and gType(setmetatable) == "function" then
            gPcall(setmetatable, t, { __metatable = "phobia" })
        end
        return t
    end
end
local string_upper = type(string.upper) == "function" and string.upper or function(t) return t end
local string_rep = type(string.rep) == "function" and string.rep or function(t, n) return string_format("%s", tostring(t)) end
local table_remove, table_concat = table.remove, table.concat

local function vecX(v) return v.X end
local function isVec(v)
    if v == nil then return false end
    local ok, x = pcall(vecX, v)
    return ok and type(x) == "number"
end

local r3d = render3d or Drawing3D
traceLib = nil
if type(trace) == "table" and type(trace.line) == "function" then
    traceLib = trace
elseif type(client) == "table" and type(client.trace_line) == "function" then
    traceLib = { line = client.trace_line }
end

local function has(lib, name)
    return type(lib) == "table" and type(lib[name]) == "function"
end

if type(r3d) ~= "table" and type(render) == "table" then
    r3d = render.d3d or render._3d
end
if type(r3d) ~= "table" then r3d = nil end

do
    local missing = {}
    local function need(lib, libName, fn)
        if not has(lib, fn) then missing[#missing + 1] = libName .. "." .. fn end
    end
    need(menu, "menu", "new_tab")
    need(client, "client", "set_event_callback")
    need(events, "events", "on_tick")
    need(entity, "entity", "get_enemies")
    need(entity, "entity", "get_info")
    need(plist, "plist", "set")
    need(rage, "rage", "get_target")
    if #missing > 0 then
        error("[Phobia] API not found: " .. table_concat(missing, ", "), 0)
    end
end

local function service(name)
    local ok, result = pcall(function() return game:GetService(name) end)
    if ok then return result end
    return nil
end

local Players     = service("Players")
local UIS         = service("UserInputService")
local TextService = service("TextService")
local GuiService  = service("GuiService")
local LP          = Players and Players.LocalPlayer

local function pickClock()
    if has(globals, "realtime") then return globals.realtime end
    if type(os) == "table" and type(os.clock) == "function" then return os.clock end
    return tick
end
local clock = pickClock()
local tickcount = has(globals, "tickcount") and globals.tickcount or nil

local get_info    = entity.get_info
local get_enemies = entity.get_enemies
local get_angles  = has(entity, "get_player_angles_deg") and entity.get_player_angles_deg or nil
local get_lby     = has(entity, "get_player_lby_deg") and entity.get_player_lby_deg or nil
local get_twist   = has(entity, "get_player_twist_deg") and entity.get_player_twist_deg or nil
local get_anim    = has(entity, "get_anim_state") and entity.get_anim_state or nil
local get_slot    = has(entity, "get_player_slot") and entity.get_player_slot or nil
local get_name    = has(entity, "get_player_name") and entity.get_player_name or nil
local get_hitbox  = has(entity, "get_player_hitbox_position") and entity.get_player_hitbox_position or nil
local plist_set   = plist.set
local plist_get   = has(plist, "get") and plist.get or nil
local API3 = {
    getpp = has(rage, "get_player_pitch") and rage.get_player_pitch or nil,
    setpp = has(rage, "override_player_pitch") and rage.override_player_pitch
        or (has(rage, "set_player_pitch") and rage.set_player_pitch or nil),
    resetpp = has(rage, "reset_player_pitch") and rage.reset_player_pitch or nil,
    resetpl = has(rage, "reset_player") and rage.reset_player
        or (has(rage, "reset_resolver") and rage.reset_resolver or nil),
    getprop = has(entity, "get_prop") and entity.get_prop or nil,
    setfp = has(aa, "override_fake_pitch") and aa.override_fake_pitch
        or (has(aa, "set_fake_pitch") and aa.set_fake_pitch or nil),
    setfpa = has(aa, "override_fake_pitch_angle") and aa.override_fake_pitch_angle
        or (has(aa, "set_fake_pitch_angle") and aa.set_fake_pitch_angle or nil),
    getfp = has(aa, "get_fake_pitch") and aa.get_fake_pitch or nil,
    setext = has(aa, "override_extended_angles") and aa.override_extended_angles
        or (has(aa, "set_extended_angles") and aa.set_extended_angles or nil),
    getext = has(aa, "get_extended_angles") and aa.get_extended_angles or nil,
    getmanual = has(aa, "get_manual") and aa.get_manual or nil,
    predict = has(movement, "predict_position") and movement.predict_position or nil,
}

local NAME    = "Phobia"
local VERSION = "v2-beta"

local ACCENT_DEFAULT = Color3.fromRGB(108, 100, 212)
local WHITE    = Color3.new(1, 1, 1)
local BLACK    = Color3.new(0, 0, 0)
local C_TEXT   = Color3.fromRGB(238, 237, 248)
local C_MUTED  = Color3.fromRGB(152, 150, 182)
local C_STROKE = Color3.fromRGB(50, 48, 80)
local C_BG0    = Color3.fromRGB(12, 11, 20)
local C_BG1    = Color3.fromRGB(20, 19, 33)
local C_GOOD   = Color3.fromRGB(110, 231, 160)
local C_FAIR   = Color3.fromRGB(245, 196, 92)
local C_BAD    = Color3.fromRGB(245, 104, 120)

local function pickFont(name)
    local ok, font = pcall(function() return Enum.Font[name] end)
    if ok and font ~= nil then return font end
    return Enum.Font.SourceSansBold
end
local FONT_MEDIUM = pickFont("GothamMedium")
local FONT_BOLD   = pickFont("GothamBold")
local FONT_BLACK  = pickFont("GothamBlack")

local DB_RESOLVER = "phobia.resolver.v1"

local function wrap180(a)
    return (a + 180) % 360 - 180
end

local function clamp(v, lo, hi)
    if v < lo then return lo end
    if v > hi then return hi end
    return v
end

local function mix(a, b, t)
    return Color3.new(a.R + (b.R - a.R) * t, a.G + (b.G - a.G) * t, a.B + (b.B - a.B) * t)
end

local function rgb(c)
    return clamp(math_floor(c.R * 255 + 0.5), 0, 255),
        clamp(math_floor(c.G * 255 + 0.5), 0, 255),
        clamp(math_floor(c.B * 255 + 0.5), 0, 255)
end

local function hex(c)
    local r, g, b = rgb(c)
    return string_format("%02X%02X%02X", r, g, b)
end

local function plain(text)
    text = tostring(text)
    text = string_gsub(text, "&", "&amp;")
    text = string_gsub(text, "<", "&lt;")
    text = string_gsub(text, ">", "&gt;")
    return text
end

local State = {
    dead = false,
    ready = false,
    alive = true,
    hp = 100,
    grounded = true, duck = false, speed = 0,
    tickN = 0,
    tickBusy = false, tickStart = 0, stage = "",
    paintBusy = false, paintStart = 0, paintStage = "",
    frame = 0,
}
local Off = {}
local Faults = {}
Roster = { n = 0 }

Diag = { stage = "", stages = {}, firstErr = "" }

function Diag.fault(stage, err, fatal)
    local n = (Diag.stages[stage] or 0) + 1
    Diag.stages[stage] = n
    if n > 5 then return end
    local msg = "[phobia] " .. tostring(stage) .. " failed: " .. tostring(err)
    if not fatal then msg = msg .. " (kept running)" end
    Diag.firstErr = msg
    Diag.lastMsg = msg
    local say = PhobiaSay or _log
    if type(say) == "function" then
        pcall(say, msg, 245, 104, 120)
    end
end

Gov = {
    ema = 0, worst = 0, since = 0, held = 0, level = 0,
    budget = 0.0125,
    hard = 0.0225,
    nextCheck = 0,
}

function Gov.feed(spent, now)
    local g = Gov
    if type(spent) ~= "number" or spent <= 0 or spent > 1 then return end
    g.ema = g.ema * 0.88 + spent * 0.12
    if spent > g.worst then g.worst = spent end
    if now < g.nextCheck then return end
    g.nextCheck = now + 0.5
    local lvl = 0
    if g.ema > g.hard or g.worst > g.hard * 1.6 then lvl = 2
    elseif g.ema > g.budget then lvl = 1 end
    if lvl > g.level then
        g.level = lvl
        g.held = 0
    elseif lvl < g.level then
        g.held = g.held + 1
        if g.held >= 4 then
            g.level = lvl
            g.held = 0
        end
    else
        g.held = 0
    end
    g.worst = 0
    FxGov = g.level
    return g.level
end

function PhobiaSay(text, r, g, b)
    text = "[" .. NAME .. "] " .. tostring(text)
    local c = rawget(_G, "client")
    if type(c) == "table" and type(c.color_log) == "function" then
        if pcall(c.color_log, r or 137, g or 131, b or 221, text) then return true end
    end
    if print ~= nil then pcall(print, text) end
    return true
end
_log = PhobiaSay
local log = PhobiaSay

local function report(name, err)
    if Diag ~= nil then Diag.fault(name, err, false) end
    local now = clock()
    local f = Faults[name]
    if f == nil then f = { n = 0, t = now, shown = 0 }; Faults[name] = f end
    if now - f.t > 5 then f.t = now; f.n = 0 end
    f.n = f.n + 1
    if f.shown < 3 then
        f.shown = f.shown + 1
        if has(client, "error") then
            if not pcall(client.error, Diag.lastMsg or "") then print(Diag.lastMsg or "") end
        else
            print(Diag.lastMsg or "")
        end
    end
    return f.n >= 8
end

local function dbRead(key)
    if has(database, "read") then
        local ok, value = pcall(database.read, key)
        if ok and value ~= nil then return value end
    end
    local mem = Config._mem
    return mem ~= nil and mem[key] or nil
end

local function dbWrite(key, value)
    local okW = false
    if has(database, "write") then
        okW = pcall(database.write, key, value)
        if okW and has(database, "flush") then pcall(database.flush) end
        if okW and has(database, "read") then
            local okR, back = pcall(database.read, key)
            if not okR or back == nil then okW = false end
        end
    end
    if okW then
        if Config._mem ~= nil then Config._mem[key] = nil end
    else
        if Config._mem == nil then Config._mem = {} end
        Config._mem[key] = value
    end
    return okW
end

local Anim = { list = {}, n = 0 }

local function ease(id, t)
    if id == 2 then
        local u = 1 - t
        return 1 - u * u * u
    elseif id == 3 then
        local u = 1 - t
        return 1 - u * u * u * u * u
    elseif id == 4 then
        if t < 0.5 then return 4 * t * t * t end
        local u = -2 * t + 2
        return 1 - u * u * u * 0.5
    elseif id == 5 then
        local u = t - 1
        return 1 + 2.70158 * u * u * u + 1.70158 * u * u
    elseif id == 7 then
        return 1 - 2 ^ (-10 * t)
    elseif id == 8 then
        if t < 0.5 then return 16 * t * t * t * t * t end
        local u = -2 * t + 2
        return 1 - u * u * u * u * u * 0.5
    elseif id == 9 then
        return t * t * t * t
    end
    return t
end

function Anim.new(value)
    return { v = value, a = value, b = value, t0 = 0, d = 0, e = 1, on = false, dirty = true }
end

function Anim.to(o, target, duration, easeId, delay, now)
    o.a = o.v
    o.b = target
    o.d = duration
    o.e = easeId or 3
    o.t0 = (now or clock()) + (delay or 0)
    if not o.on then
        o.on = true
        local n = Anim.n + 1
        Anim.n = n
        Anim.list[n] = o
    end
end

function Anim.set(o, value)
    o.v = value
    o.a = value
    o.b = value
    o.d = 0
    o.t0 = 0
    o.dirty = true
end

function Anim.step(now)
    local list, n = Anim.list, Anim.n
    local i = 1
    while i <= n do
        local o = list[i]
        local t = now - o.t0
        if t >= o.d then
            o.v = o.b
            o.on = false
            o.dirty = true
            list[i] = list[n]
            list[n] = nil
            n = n - 1
        else
            if t > 0 then
                o.v = o.a + (o.b - o.a) * ease(o.e, t / o.d)
                o.dirty = true
            end
            i = i + 1
        end
    end
    Anim.n = n
end

local function new(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props) do o[k] = v end
    if parent then o.Parent = parent end
    return o
end

local function mount(gui)
    local ok = pcall(function() gui.Parent = game:GetService("CoreGui") end)
    if ok then
        local okParent, parent = pcall(function() return gui.Parent end)
        if okParent and parent ~= nil then return end
    end
    pcall(function()
        local playerGui = LP ~= nil and LP:FindFirstChildOfClass("PlayerGui") or nil
        if playerGui ~= nil then gui.Parent = playerGui end
    end)
end

local function colorSeq3(a, b, c)
    if ColorSequenceKeypoint then
        local ok, seq = pcall(function()
            return ColorSequence.new({
                ColorSequenceKeypoint.new(0, a),
                ColorSequenceKeypoint.new(0.5, b),
                ColorSequenceKeypoint.new(1, c),
            })
        end)
        if ok then return seq end
    end
    return ColorSequence.new(a, b)
end

local function numSeq3(a, b, c)
    if NumberSequenceKeypoint then
        local ok, seq = pcall(function()
            return NumberSequence.new({
                NumberSequenceKeypoint.new(0, a),
                NumberSequenceKeypoint.new(0.5, b),
                NumberSequenceKeypoint.new(1, c),
            })
        end)
        if ok then return seq end
    end
    return NumberSequence.new(a, b)
end

local function row(parent, padding)
    return new("UIListLayout", {
        FillDirection = Enum.FillDirection.Horizontal,
        VerticalAlignment = Enum.VerticalAlignment.Center,
        SortOrder = Enum.SortOrder.LayoutOrder,
        Padding = UDim.new(0, padding),
    }, parent)
end

local function fadeAdd(list, inst, prop, base)
    local n = #list
    list[n + 1] = inst
    list[n + 2] = prop
    list[n + 3] = base
end

local function fadeApply(list, alpha)
    for i = 1, #list, 3 do
        list[i][list[i + 1]] = 1 - (1 - list[i + 2]) * alpha
    end
end

local measure, textWidth, viewport, cameraPosition, pointer
local Pointer = { mode = 0 }
do
local GLYPH = { P = 0.743, h = 0.702, o = 0.678, b = 0.700, i = 0.326, a = 0.639 }
local MBox = Vector2.new(4096, 4096)
local MCache, MCacheN = {}, 0
measure = function(text, size, font)
    local key = text .. "|" .. size .. "|" .. tostring(font)
    local cached = MCache[key]
    if cached ~= nil then return cached end
    local out = nil
    if TextService then
        local ok, bounds = pcall(function()
            return TextService:GetTextSize(text, size, font, MBox)
        end)
        if ok and bounds then
            local x = bounds.X
            if type(x) == "number" and x > 0 then out = x end
        end
    end
    if out == nil then
        local total = 0
        for i = 1, #text do
            total = total + (GLYPH[string_sub(text, i, i)] or 0.62)
        end
        out = math_floor(size * total + 0.5)
    end
    if MCacheN > 512 then
        MCache, MCacheN = {}, 0
    end
    MCache[key] = out
    MCacheN = MCacheN + 1
    return out
end

textWidth = function(text, size)
    local total = 0
    for i = 1, #text do
        total = total + (GLYPH[string_sub(text, i, i)] or 0.62)
    end
    return math_floor(size * total + 0.5)
end

viewport = function()
    local w, h
    if has(render, "screen_size") then
        local ok, a, b = pcall(render.screen_size)
        if ok then w, h = a, b end
    end
    if not (type(w) == "number" and type(h) == "number" and w > 100 and h > 100) then
        local ok, a, b = pcall(function()
            local size = workspace.CurrentCamera.ViewportSize
            return size.X, size.Y
        end)
        if ok then w, h = a, b end
    end
    if not (type(w) == "number" and type(h) == "number" and w > 100 and h > 100) then
        w, h = 1920, 1080
    end
    return w, h
end

cameraPosition = function()
    local ok, pos = pcall(function() return workspace.CurrentCamera.CFrame.Position end)
    if ok then return pos end
    return nil
end

local function uisPointer()
    local v = UIS:GetMouseLocation()
    return v.X, v.Y, UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
end
local function enginePointer()
    local x, y = input.get_mouse_position()
    return x, y, input.is_mouse_down(1)
end
pointer = function()
    local mode = Pointer.mode
    if mode == 0 then
        mode = 3
        if UIS then
            local ok, x = pcall(uisPointer)
            if ok and type(x) == "number" then mode = 1 end
        end
        if mode == 3 and has(input, "get_mouse_position") and has(input, "is_mouse_down") then mode = 2 end
        Pointer.mode = mode
    end
    if mode == 1 then
        local ok, x, y, down = pcall(uisPointer)
        if ok then return x, y, down == true end
    elseif mode == 2 then
        local ok, x, y, down = pcall(enginePointer)
        if ok and type(x) == "number" then return x, y, down == true end
    end
    return 0, 0, false
end
end

local Theme = {}
function Theme.set(c)
    Theme.accent = c
    Theme.light = mix(c, WHITE, 0.45)
    Theme.soft = mix(c, WHITE, 0.3)
    Theme.deep = mix(c, BLACK, 0.2)
    Theme.hex = hex(mix(c, WHITE, 0.2))
    Theme.r, Theme.g, Theme.b = rgb(mix(c, WHITE, 0.2))
end
Theme.set(ACCENT_DEFAULT)

local Me = { h = LP, known = false, foot = 3, footAt = 0, rigAt = 0, rigN = 0, rigS = {}, src = 0 }

local function median(t)
    local n = #t
    if n == 0 then return nil end
    local copy = {}
    for i = 1, n do copy[i] = t[i] end
    table.sort(copy)
    if n % 2 == 1 then return copy[(n + 1) / 2] end
    return (copy[n / 2] + copy[n / 2 + 1]) * 0.5
end

do
Me.isVec = isVec

function Me.handle()
    if has(entity, "get_local_player") then
        local ok, h = pcall(entity.get_local_player)
        if ok and h ~= nil then
            Me.h = h
            return h
        end
    end
    Me.h = LP
    return LP
end

function Me.poll()
    local h = Me.handle()
    local hp, alive = nil, nil
    if has(entity, "get_player_health") then
        local ok, v = pcall(entity.get_player_health, h)
        if ok and type(v) == "number" then hp = v end
    end
    if has(entity, "is_alive") then
        local ok, v = pcall(entity.is_alive, h)
        if ok and type(v) == "boolean" then alive = v end
    end
    if (hp ~= nil and hp > 0) or alive == true then
        Me.known = true
        State.alive = true
        if hp ~= nil and hp > 0 then State.hp = hp end
    elseif Me.known then
        State.alive = false
        State.hp = 0
    end
end

local function rootPosition() return LP.Character.HumanoidRootPart.Position end
local function infoPosition(h) return get_info(h).position end

Me.binds = { left = 0, right = 0 }
function Me.position()
    local h = Me.h
    if has(entity, "get_player_position") then
        local ok, p = pcall(entity.get_player_position, h)
        if ok and isVec(p) then return p end
    end
    local ok, p = pcall(infoPosition, h)
    if ok and isVec(p) then return p end
    ok, p = pcall(rootPosition)
    if ok and isVec(p) then return p end
    return nil
end

function Me.speedOf(dt)
    local now = clock()
    local p = Me.position()
    if not isVec(p) then return nil end
    local ax, az = Me.sx, Me.sz
    local at = Me.sat or 0
    Me.sx, Me.sz, Me.sat = p.X, p.Z, now
    if ax == nil or now - at < dt or now <= at then return nil end
    local dx, dz = p.X - ax, p.Z - az
    return math.sqrt(dx * dx + dz * dz) / (now - at)
end

PHSpeedOf = Me.speedOf

local function headDelta(h, pos)
    local head = get_hitbox(h, "head")
    return head.Y - pos.Y
end
local function rigFoot(now)
    if now < Me.rigAt then
        if Me.rigN > 0 then return Me.rigY, median(Me.rigS) end
        return nil
    end
    Me.rigAt = now + 0.4
    local ch
    pcall(function() ch = Me.h.Character end)
    if ch == nil then return nil end
    local root
    pcall(function() root = ch:FindFirstChild("HumanoidRootPart") end)
    if root == nil then pcall(function() root = ch.HumanoidRootPart end) end
    if root == nil then return nil end
    local okR, rp = pcall(function() return root.Position end)
    if not okR or not isVec(rp) then return nil end
    local lowest
    local okD, parts = pcall(function() return ch:GetDescendants() end)
    if okD and type(parts) == "table" then
        for i = 1, #parts do
            local part = parts[i]
            local ok, pos = pcall(function() return part.Position end)
            if ok and isVec(pos) then
                local half = 0
                local okS, size = pcall(function() return part.Size end)
                if okS and isVec(size) and type(size.Y) == "number" then half = size.Y * 0.5 end
                local bottom = pos.Y - half
                if lowest == nil or bottom < lowest then lowest = bottom end
            end
        end
    end
    if lowest == nil then
        if Me.rigN > 0 then return Me.rigY, median(Me.rigS) end
        return nil
    end
    local off = rp.Y - lowest
    if off < -1 or off > 8 then
        if Me.rigN > 0 then return Me.rigY, median(Me.rigS) end
        return nil
    end
    local n = Me.rigN + 1
    if n > 6 then
        for i = 1, 5 do Me.rigS[i] = Me.rigS[i + 1] end
        n = 6
    end
    Me.rigS[n] = off
    Me.rigN = n
    Me.rigY = rp.Y
    return rp.Y, median(Me.rigS)
end

function Me.calibrate(now, pos)
    local rigY, rigOff = rigFoot(now)
    if rigY ~= nil and rigOff ~= nil then
        local drop = rigY - pos.Y
        if drop > -0.8 and drop < 0.8 then
            Me.foot = clamp(rigOff, 0, 6)
            Me.src = 1
            return
        end
        if math_abs(drop - rigOff) < 0.8 then
            Me.foot = 0
            Me.src = 2
            return
        end
    end
    if now < Me.footAt or get_hitbox == nil then return end
    Me.footAt = now + 2
    local ok, dy = pcall(headDelta, Me.h, pos)
    if ok and type(dy) == "number" then
        if dy > 3.6 and dy < 9 then
            Me.foot = 0
            Me.src = 3
        elseif dy > 0.3 then
            Me.foot = clamp(4.6 - dy, 0, 3.4)
            Me.src = 4
        end
    end
end

function Me.feet(now)
    local p = Me.position()
    if p ~= nil then
        Me.calibrate(now, p)
        return p.X, p.Y - Me.foot, p.Z
    end
    local c = cameraPosition()
    if isVec(c) then return c.X, c.Y - 4.6, c.Z end
    return nil
end

function Me.head(now)
    if get_hitbox ~= nil then
        local ok, p = pcall(get_hitbox, Me.h, "head")
        if ok and isVec(p) then return p.X, p.Y, p.Z end
    end
    local x, y, z = Me.feet(now)
    if x == nil then return nil end
    return x, y + 4.5, z
end
end

local cfg = {
    ai_peek_step = 1, ai_peek_headonly = true,
    ai_peek_refine = true, ai_peek_brake = true, ai_peek_radial = true,
}
local Bind = {}

-- Only use a real, already registered native Backtrack element. Do not
-- manufacture a flag when the game does not expose the feature to the user.
Config.Backtrack = { ref = nil, active = false, owned = false }
function Config.Backtrack.detect()
    local B = Config.Backtrack
    if not has(ui, "reference") then return false end
    local ok, ref = pcall(ui.reference, "Misc_Backtrack")
    if not ok or type(ref) ~= "table" or ref._flag ~= "Misc_Backtrack"
        or ref._elem == nil or type(ref.get) ~= "function" or type(ref.set) ~= "function" then
        return false
    end
    local okGet, value = pcall(ref.get, ref)
    if not okGet or type(value) ~= "boolean" then return false end
    B.ref = ref
    return true
end
function Config.Backtrack.stop()
    local B = Config.Backtrack
    if B.owned and B.ref ~= nil then
        local ok, current = pcall(B.ref.get, B.ref)
        if ok and current == true then pcall(B.ref.set, B.ref, B.saved) end
    end
    B.owned = false
    B.active = false
    B.saved = nil
end
function Config.Backtrack.tick()
    local B = Config.Backtrack
    if B.ref == nil then return end
    if cfg.bt_native ~= true then
        if B.active then B.stop() end
        return
    end
    if B.active then return end
    B.active = true
    local ok, previous = pcall(B.ref.get, B.ref)
    if not ok or type(previous) ~= "boolean" then return end
    B.saved = previous
    if previous == false then
        local okSet = pcall(B.ref.set, B.ref, true)
        local okRead, current = pcall(B.ref.get, B.ref)
        B.owned = okSet and okRead and current == true
    end
end
Chat.canSay = false
Chat.sending = 0
Chat.sent = 0
Chat.msgs = 0
Chat.cmds = 0
Chat.lastErr = ""
Chat.nextAuto = 0
Chat.lastKill = 0

Config.Say = {}
do
    local ok, c = pcall(function() return chat end)
    if ok and type(c) == "table" then Config.Say.api = c end
end
if client ~= nil and type(client) == "table" then
    if type(client.say) == "function" then Config.Say.say = client.say end
    if type(client.chat) == "function" then Config.Say.chat = client.chat end
end
do
    local ok, svc = pcall(getServiceMock, "TextChatService")
    if ok and svc ~= nil and type(svc.SendAsync) == "function" then Config.Say.tcs = svc end
end
if Config.Say.say ~= nil or Config.Say.chat ~= nil or Config.Say.tcs ~= nil or (Config.Say.api ~= nil and type(Config.Say.api.send) == "function") then
    Chat.canSay = true
end

function Chat.say(msg, teamOnly)
    if type(msg) ~= "string" or msg == "" then return false end
    if not Chat.canSay or Chat.sending > 3 then return false end
    Chat.sending = Chat.sending + 1
    local ok, err = false, "no chat member"
    if Config.Say.say ~= nil then
        ok, err = pcall(Config.Say.say, msg)
    elseif Config.Say.chat ~= nil then
        ok, err = pcall(Config.Say.chat, msg, teamOnly == true)
    elseif Config.Say.api ~= nil and type(Config.Say.api.send) == "function" then
        ok, err = pcall(Config.Say.api.send, msg)
    elseif Config.Say.tcs ~= nil then
        ok, err = pcall(Config.Say.tcs.SendAsync, Config.Say.tcs, msg)
    end
    Chat.sending = Chat.sending - 1
    if ok then
        Chat.sent = Chat.sent + 1
        Chat.lastErr = ""
        if cfg.log_chat then logLine("chat", msg) end
    else
        Chat.lastErr = tostring(err)
    end
    return ok
end

function Chat.fill(fmt, name, hpLeft, weapon)
    if type(fmt) ~= "string" or fmt == "" then return "" end
    local out = fmt
    out = out:gsub("{name}", name or "enemy")
    out = out:gsub("{hp}", type(hpLeft) == "number" and tostring(math_floor(hpLeft + 0.5)) or "?")
    out = out:gsub("{weapon}", weapon or "?")
    return out
end

local function senderOf(m)
    if type(m) ~= "table" then return nil end
    if m.TextSource ~= nil then return m.TextSource end
    if m.sender ~= nil then return m.sender end
    return m.from
end

local function commandRouter(sender, text)
    Chat.msgs = Chat.msgs + 1
    if type(text) ~= "string" or not cfg.chat_cmd then return end
    local t = text:match("^%s*(.-)%s*$")
    local pre = (type(cfg.chat_prefix) == "string" and cfg.chat_prefix ~= "") and cfg.chat_prefix or "."
    if t:sub(1, #pre) ~= pre then return end
    local cmd, args = t:sub(#pre + 1):match("^([^%s]+)%s*(.*)$")
    if cmd == nil then return end
    cmd = cmd:lower()
    Chat.cmds = Chat.cmds + 1
    if cmd == "ping" then
        Chat.say("pong")
    elseif cmd == "stats" then
        local st = Chat.stats
        if type(st) == "table" then
            local done = st.hits + st.miss
            local rate = done > 0 and math_floor(st.hits / done * 100 + 0.5) or 0
            Chat.say(string_format("kills %d | hits %d | hit rate %d%%", st.kills, st.hits, rate))
        end
    elseif cmd == "aa" then
        local A = AA
        Chat.say(string_format("aa %s | pitch %s | %s | ext %s",
            tostring(cfg.aa_pitch), tostring(A.visPitchTag or "-"),
            A.visSide and "right" or "left", tostring(A.extLast or "-")))
    end
end

function Chat.attach()
    if Config.Say.api == nil or type(Config.Say.api.on_message) ~= "function" then return false end
    local ok = pcall(function()
        Config.Say.api.on_message(function(sender, text, isTeam, channelName, messageObj)
            commandRouter(senderOf(messageObj) or sender, text)
        end)
    end)
    return ok
end

function Chat.tick(now)
    if not cfg.chat_auto then return end
    local every = cfg.chat_every
    if type(every) ~= "number" or every < 5 then every = 30 end
    if Chat.nextAuto == 0 then Chat.nextAuto = now + every end
    if now < Chat.nextAuto then return end
    Chat.nextAuto = now + every
    local txt = Chat.fill(cfg.chat_text, nil, nil, nil)
    if txt ~= "" then Chat.say(txt) end
end

Chat.attach()

local Menu = {
    items = {}, byKey = {}, keys = {}, pos = {},
    dirty = true, nextPoll = 0, saveAt = nil, ready = false, onChange = nil, act = nil,
}
do

local function hget(h) return h:get() end
local function hvis(h, v) h:set_visible(v) end
local function markDirty() Menu.dirty = true end

DEF = {}

local function stubHandle(default)
    local value = default
    local h = {}
    function h.get() return value end
    function h.set(_, v) value = v end
    function h.set_visible() end
    return h
end

local function register(key, kind, handle, default, parent, cond)
    if DEF ~= nil and DEF[key] == nil then DEF[key] = default end
    if handle == nil then handle = stubHandle(default) end
    local it = { key = key, kind = kind, h = handle, def = default, parent = parent, cond = cond, vis = true, val = false, live = 0 }
    Menu.items[#Menu.items + 1] = it
    Menu.byKey[key] = it
    if kind == "key" then
        Menu.keys[#Menu.keys + 1] = it
        Bind[key] = false
    elseif kind ~= "label" and kind ~= "button" then
        it.val = true
        cfg[key] = default
    end
    return it
end

local function tryToggle(sec, text, default) return sec:new_toggle(text, default, markDirty) end
local function trySlider(sec, text, lo, hi, default, suffix) return sec:new_slider(text, lo, hi, default, 0, suffix, markDirty) end
local function tryCombo(sec, text, opts, default) return sec:new_combobox(text, opts, default, markDirty) end
local function tryKey(sec, text, mode) return sec:new_keybind(text, mode) end

BindFallback = {}
CHEAT_KEYS = {}
local function tryLabel(sec, text) return sec:new_label(text) end
local function tryText(sec, text, ph, def) return sec:new_textbox(text, ph, def, markDirty) end
local function tryButton(sec, text, fn) return sec:new_button(text, fn) end

local function created(ok, handle)
    if ok then return handle end
    report("menu", handle)
    return nil
end

local function toggle(sec, key, text, default, parent, cond)
    return register(key, "toggle", created(pcall(tryToggle, sec, text, default)), default, parent, cond)
end

local function slider(sec, key, text, lo, hi, default, suffix, parent, cond)
    local it = register(key, "slider", created(pcall(trySlider, sec, text, lo, hi, default, suffix)), default, parent, cond)
    it.lo = lo
    it.hi = hi
    return it
end

local function combo(sec, key, text, opts, default, parent, cond)
    local it = register(key, "combo", created(pcall(tryCombo, sec, text, opts, default)), default, parent, cond)
    it.opts = opts
    return it
end

local function choice(sec, key, text, opts, default, parent, cond)
    return combo(sec, key, text, opts, default, parent, cond)
end

local function keybind(sec, key, text, mode, parent, cond)
    return register(key, "key", created(pcall(tryKey, sec, text, mode)), false, parent, cond)
end


local function button(sec, key, text, parent, cond)
    local function press() Menu.act = key end
    return register(key, "button", created(pcall(tryButton, sec, text, press)), nil, parent, cond)
end

local function textbox(sec, key, text, ph, def, parent, cond)
    local it = register(key, "text", created(pcall(tryText, sec, text, ph, def)), def, parent, cond)
    it.ph = ph
    return it
end

local function label(sec, key, text, parent, cond)
    return register(key, "label", created(pcall(tryLabel, sec, text)), nil, parent, cond)
end

local function colorParts(c) return c.R, c.G, c.B end
local function toColor(a, b, c)
    if type(a) == "number" and type(b) == "number" and type(c) == "number" then
        if a <= 1 and b <= 1 and c <= 1 then return Color3.new(a, b, c) end
        return Color3.fromRGB(a, b, c)
    end
    if a ~= nil then
        local ok, r, g, bl = pcall(colorParts, a)
        if ok and type(r) == "number" and type(g) == "number" and type(bl) == "number" then return a end
    end
    return nil
end

local function readValue(it)
    local ok, a, b, c = pcall(hget, it.h)
    if not ok then return nil end
    local kind = it.kind
    if kind == "text" then
        if type(a) ~= "string" or a == "" then return nil end
        return a
    end
    if kind == "toggle" then
        return a == true
    elseif kind == "slider" then
        return tonumber(a)
    elseif kind == "combo" then
        local opts = it.opts
        if type(a) == "number" and opts[a] ~= nil then a = opts[a] end
        if type(a) ~= "string" then return nil end
        for i = 1, #opts do
            if opts[i] == a then return a end
        end
        return nil
    elseif kind == "color" then
        return toColor(a, b, c)
    end
    return nil
end

function Menu.sync(now)
    Menu.dirty = false
    Menu.passes = (Menu.passes or 0) + 1
    if Menu.passes <= 3 then Menu.visDirty = true end
    Menu.nextPoll = now + (Menu.isOpen and 0.25 or 1.0)
    local items = Menu.items
    local changed = false
    for i = 1, #items do
        local it = items[i]
        if it.val then
            local v = readValue(it)
            if v ~= nil then
                if it.kind == "color" then
                    local r, g, b = rgb(v)
                    local id = r * 65536 + g * 256 + b
                    if id ~= it.id then
                        it.id = id
                        cfg[it.key] = v
                        changed = true
                    end
                elseif v ~= cfg[it.key] then
                    cfg[it.key] = v
                    changed = true
                end
            end
        end
    end
    if Menu.isOpen ~= false or Menu.visDirty then
        Menu.visDirty = false
        for i = 1, #items do
            local it = items[i]
            if it.parent ~= nil or it.cond ~= nil then
                local vis = (it.parent == nil or cfg[it.parent] == true) and (it.cond == nil or it.cond() == true)
                if vis ~= it.vis then
                    it.vis = vis
                    pcall(hvis, it.h, vis)
                    Menu.visChanged = true
                end
            end
        end
    end
    if changed then
        Menu.visDirty = true
        local okV, errV = pcall(function()
            for i = 1, #items do
                local it = items[i]
                if it.parent ~= nil or it.cond ~= nil then
                    local vis = (it.parent == nil or cfg[it.parent] == true) and (it.cond == nil or it.cond() == true)
                    if vis ~= it.vis then
                        it.vis = vis
                        pcall(hvis, it.h, vis)
                        Menu.visChanged = true
                    end
                end
            end
        end)
        if not okV then report("menu.visible", errV) end
        Menu.lastChange = Menu.passes
        if Menu.onChange then Menu.onChange() end
    end
end

local canKeyDown = has(input, "is_key_down")
local function keyHeld(name)
    if has(input, "is_typing") then
        local ok, typing = pcall(input.is_typing)
        if ok and typing == true then return false end
    end
    local ok, down = pcall(input.is_key_down, name)
    return ok and down == true
end

function Menu.pollKeys()
    local list = Menu.keys
    for i = 1, #list do
        local it = list[i]
        local on = false
        if it.vis then
            local ok, v = pcall(hget, it.h)
            if ok then
                local kind = type(v)
                if kind == "table" then
                    v = v.active or v.enabled or v.state or v[1]
                elseif kind == "string" and v ~= "" and canKeyDown then
                    v = keyHeld(v)
                end
                on = v == true
            else
                on = Bind[it.key] == true
            end
            it.live = it.live + 1
        else
            it.live = 0
        end
        Bind[it.key] = on
    end
end

local function soundNames()
    local names = nil
    if has(sounds, "get_hitsound_names") then
        local ok, list = pcall(sounds.get_hitsound_names)
        if ok and type(list) == "table" and #list > 0 then
            names = {}
            for i = 1, #list do
                if type(list[i]) == "string" then names[#names + 1] = list[i] end
            end
        end
    end
    if names == nil or #names == 0 then
        names = { "skeet", "neverlose", "fatality", "bell", "bubble", "pop", "ding", "click", "coin", "hit" }
    end
    return names
end

local function pick(names, wanted)
    for i = 1, #names do
        if names[i] == wanted then return wanted end
    end
    return names[1]
end

-- Icon ids from icon sets already shipped for this engine, so they resolve in
-- game instead of loading as a blank square. To swap an icon, edit one line.
-- Whole pool available here:
--   crosshair 10709818534 · aa 10734940376 · mouse 10734898592
--   players   10747373176 · world 10723404337 · brush 10734910187
--   code      10709807111 · settings 10734950309 · configs 10723387563
--   save      10734941499 · search 10734943674 · chevron 10709790948
--   check     10709790644 · sliders 10734963191
local ICONS = {
    -- home-вкладка иконки не имеет: у неё вместо картинки буква "P".
    aa = "rbxassetid://10734940376",      -- aa
    rage = "rbxassetid://10709818534",    -- crosshair
    exploit = "rbxassetid://10709807111", -- code: скриптовые эксплойты
    visuals = "rbxassetid://10734910187", -- brush: рисуем мир и эффекты
    misc = "rbxassetid://10734950309",    -- settings
}

local function newTab(name, icon)
    if icon ~= nil then
        local ok, tab = pcall(menu.new_tab, name, icon)
        if ok and tab ~= nil then return tab end
    end
    -- Older engine builds take no icon argument; fall back without one.
    local ok2, tab2 = pcall(menu.new_tab, name)
    if ok2 and tab2 ~= nil then return tab2 end
    return nil
end

function Menu.build()
    -- Brand tab: обычное имя, без иконки.
    local tHome = newTab(NAME)
    local tAA   = newTab("Anti-aim", ICONS.aa)
    local tRage = newTab("Rage", ICONS.rage)
    local tExp  = newTab("Exploit", ICONS.exploit)
    local tVis  = newTab("Visuals", ICONS.visuals)
    local tMisc = newTab("Misc", ICONS.misc)
    if tHome == nil or tAA == nil or tRage == nil then
        log("menu: engine refused to create tabs", 245, 104, 120)
        return
    end
    local function aaOn() return cfg.aa == true end

    -- Phobia: только информация — о сборке и об игроке. Ни одного контрола,
    -- поэтому пустые label используются как отбивки между блоками.
    local function info(fn, fallback)
        local ok, v = pcall(fn)
        if ok and v ~= nil and (type(v) == "string" or type(v) == "number") and tostring(v) ~= "" then
            return tostring(v)
        end
        return fallback
    end
    local userName = LP ~= nil and info(function() return LP.Name end, nil) or nil
    local userDisplay = LP ~= nil and info(function() return LP.DisplayName end, nil) or nil
    local userId = LP ~= nil and info(function() return LP.UserId end, nil) or "?"
    local placeId = info(function() return game.PlaceId end, "?")
    local stamp = info(function() return os.date("%Y-%m-%d  %H:%M") end, "?")
    local controls = Menu.items ~= nil and #Menu.items or 0
    local who = userName or "?"
    if userDisplay ~= nil and userDisplay ~= userName then
        who = who .. "  (" .. userDisplay .. ")"
    end

    -- Движок не даёт разделителей и стилей внутри секции, поэтому «карточка»
    -- собрана из текста: заголовок, подпись, линейка, пары «ключ — значение»
    -- с выровненным ключом.
    local RULE = string_rep("\226\148\128", 26)
    local function pair(key, value)
        return string_format("%-9s %s", key, value)
    end

    local sInfo = tHome:new_section(NAME, "Left")
    label(sInfo, "info_title", string_upper(NAME) .. "   " .. VERSION)
    label(sInfo, "info_tag", "open source anti-aim for Penablox")
    label(sInfo, "info_rule1", RULE)
    label(sInfo, "info_mod1", pair("resolver", "v2 · adaptive · anti-bruteforce"))
    label(sInfo, "info_mod2", pair("exploits", "extended yaw · anti-resolver · asym"))
    label(sInfo, "info_mod3", pair("visuals", "watermark · indicators · island"))
    label(sInfo, "info_rule2", RULE)
    label(sInfo, "info_build", pair("build", "6 tabs · " .. tostring(controls) .. " controls"))
    label(sInfo, "info_license", pair("license", "open source · at your own risk"))

    local sUser = tHome:new_section("Player", "Right")
    label(sUser, "user_head", string_upper("player"))
    label(sUser, "user_name", pair("name", who))
    label(sUser, "user_id", pair("user id", userId))
    label(sUser, "user_place", pair("place", placeId))
    label(sUser, "user_rule1", RULE)
    label(sUser, "user_loaded", pair("loaded", stamp))
    label(sUser, "user_chat", pair("chat", ".ping  .stats  .aa"))
    label(sUser, "user_rule2", RULE)
    label(sUser, "user_hint", "drag HUD panels while the menu is open")

    local sAA = tAA:new_section("Angles", "Left")
    toggle(sAA, "aa", "Anti-aim", false)
    combo(sAA, "aa_pitch", "Pitch mode", { "Adaptive", "Down", "Up", "Zero", "Jitter", "Random", "Sweep" }, "Adaptive", "aa")
    combo(sAA, "aa_yaw", "Yaw mode",
        { "Adaptive", "Center", "Offset", "3-Way", "5-Way", "Skitter", "Sway", "Sawtooth", "Burst", "Zigzag", "Noise", "Step-hold", "Spin", "Random", "Off" },
        "Adaptive", "aa")
    slider(sAA, "aa_range", "Yaw range", 0, 90, 35, "°", "aa", function()
        local m = cfg.aa_yaw
        return m ~= "Adaptive" and m ~= "Spin" and m ~= "Off"
    end)
    combo(sAA, "aa_body", "Body yaw mode", { "Opposite", "Static", "Jitter", "Random", "Anti-brute", "Poison", "LBY" }, "Opposite", "aa")
    keybind(sAA, "aa_invert", "Invert side", "Toggle", "aa", function()
        return cfg.aa_body == "Static" or (cfg.aa_def == true
            and (cfg.aa_air_body == "Static" or cfg.aa_peek_body == "Static"))
    end)
    toggle(sAA, "aa_brute", "Anti brute-force", false, "aa")
    toggle(sAA, "def_breaker", "Defensive breaker", false, "aa")
    local sPose = tAA:new_section("Manual & pose", "Left")
    toggle(sPose, "aa_manual", "Manual yaw", false, "aa")
    keybind(sPose, "aa_left", "Manual left", "Toggle", "aa_manual", aaOn)
    keybind(sPose, "aa_right", "Manual right", "Toggle", "aa_manual", aaOn)
    toggle(sPose, "aa_swap", "Swap manual sides", false, "aa_manual", aaOn)
    toggle(sPose, "aa_pose", "Static fake pose", false, "aa")
    combo(sPose, "aa_pose_side", "Fake pose side", { "Left", "Right", "Back", "Adaptive" }, "Right", "aa_pose")
    toggle(sPose, "aa_fakepitch", "Fake pitch desync", false, "aa")
    combo(sPose, "aa_fp_mode", "Fake pitch mode", { "Down", "Up", "Jitter", "Random", "Zero" }, "Down", "aa_fakepitch")
    slider(sPose, "aa_fp_angle", "Fake pitch angle", -20, 20, 0, "\194\176", "aa_fakepitch")
    toggle(sPose, "aa_lean", "Body lean", false, "aa")
    slider(sPose, "aa_lean_val", "Lean amount", -100, 100, 60, "%", "aa_lean")

    local sExt = tExp:new_section("Extended yaw", "Left")
    toggle(sExt, "ext_on", "Extended yaw", false)
    combo(sExt, "ext_mode", "Lean mode",
        { "Static", "Desync sync", "Breath", "Shot kick", "Anti-peek", "Windup" }, "Desync sync", "ext_on")
    slider(sExt, "ext_amount", "Lean amount", 0, 100, 70, "%", "ext_on")
    slider(sExt, "ext_rate", "Breath rate", 1, 10, 4, "x", "ext_on", function() return cfg.ext_mode == "Breath" end)
    slider(sExt, "ext_shot_ms", "Kick window", 50, 500, 220, "ms", "ext_on", function() return cfg.ext_mode == "Shot kick" end)

    local sAres = tExp:new_section("Anti-resolver", "Left")
    toggle(sAres, "ares_on", "Anti-resolver", false)
    slider(sAres, "ares_strength", "Chaos", 0, 100, 70, "%", "ares_on")
    slider(sAres, "ares_period", "Pose period", 2, 32, 9, "t", "ares_on")
    toggle(sAres, "ares_hold", "Hold pose while choked", true, "ares_on")
    toggle(sAres, "ares_snap", "Snap on damage", true, "ares_on")
    toggle(sAres, "ares_poison", "Poison windows", true, "ares_on")
    slider(sAres, "ares_poison_ms", "Poison length", 80, 600, 240, "ms", "ares_on",
        function() return cfg.ares_poison == true end)

    local sAsym = tExp:new_section("Asymmetric desync", "Right")
    toggle(sAsym, "asym_on", "Asymmetric desync", false)
    combo(sAsym, "asym_mode", "Mode", { "Skew", "Mirror", "Creep" }, "Skew", "asym_on")
    slider(sAsym, "asym_real", "Real angle", 0, 86, 22, "\194\176", "asym_on",
        function() return cfg.asym_mode == "Skew" end)
    slider(sAsym, "asym_fake", "Fake angle", 0, 86, 84, "\194\176", "asym_on",
        function() return cfg.asym_mode == "Skew" end)
    slider(sAsym, "asym_period", "Mirror period", 1, 32, 8, "t", "asym_on",
        function() return cfg.asym_mode == "Mirror" end)
    label(sAsym, "asym_hint", "Real and fake body angles differ on purpose")

    local sPeek = tExp:new_section("AI peek", "Right")
    toggle(sPeek, "ai_peek", "AI peek", false)
    keybind(sPeek, "ai_peek_key", "Activation key", "Hold", "ai_peek")
    slider(sPeek, "ai_peek_range", "Search range", 4, 22, 12, "st", "ai_peek")
    slider(sPeek, "ai_peek_dmg", "Min damage", 1, 60, 15, "hp", "ai_peek")
    toggle(sPeek, "ai_peek_wallbang", "Allow wallbang", true, "ai_peek")
    toggle(sPeek, "ai_peek_predict", "Predict target", true, "ai_peek")
    toggle(sPeek, "ai_peek_waitdt", "Wait for double tap", false, "ai_peek")
    toggle(sPeek, "ai_peek_brake", "Brake before peek", true, "ai_peek")
    slider(sPeek, "ai_peek_step", "Peek step", 0.5, 2.5, 1, "st", "ai_peek")
    toggle(sPeek, "peek_flush", "Flush fake lag on return", false, "ai_peek")

    local sDef = tAA:new_section("Defensive", "Right")
    toggle(sDef, "aa_def", "Defensive AA", false)
    combo(sDef, "aa_state_sel", "Edit state", { "Global", "In air", "On peek" }, "Global")
    combo(sDef, "aa_air_pitch", "Air pitch", { "Adaptive", "Down", "Up", "Zero", "Jitter", "Random", "Sweep" }, "Adaptive", "aa_def", function() return cfg.aa_state_sel == "In air" end)
    combo(sDef, "aa_air_yaw", "Air yaw", { "Adaptive", "Center", "Offset", "3-Way", "5-Way", "Skitter", "Sway", "Sawtooth", "Burst", "Zigzag", "Noise", "Step-hold", "Spin", "Random", "Off" }, "Center", "aa_def", function() return cfg.aa_state_sel == "In air" end)
    slider(sDef, "aa_air_range", "Air yaw range", 0, 90, 55, "°", "aa_def", function() return cfg.aa_state_sel == "In air" end)
    combo(sDef, "aa_air_body", "Air body yaw", { "Opposite", "Static", "Jitter", "Random", "Anti-brute", "Poison", "LBY" }, "Jitter", "aa_def", function() return cfg.aa_state_sel == "In air" end)
    combo(sDef, "aa_peek_pitch", "Peek pitch", { "Adaptive", "Down", "Up", "Zero", "Jitter", "Random", "Sweep" }, "Adaptive", "aa_def", function() return cfg.aa_state_sel == "On peek" end)
    combo(sDef, "aa_peek_yaw", "Peek yaw", { "Adaptive", "Center", "Offset", "3-Way", "5-Way", "Skitter", "Sway", "Sawtooth", "Burst", "Zigzag", "Noise", "Step-hold", "Spin", "Random", "Off" }, "Center", "aa_def", function() return cfg.aa_state_sel == "On peek" end)
    slider(sDef, "aa_peek_range", "Peek yaw range", 0, 90, 55, "°", "aa_def", function() return cfg.aa_state_sel == "On peek" end)
    combo(sDef, "aa_peek_body", "Peek body yaw", { "Opposite", "Static", "Jitter", "Random", "Anti-brute", "Poison", "LBY" }, "Jitter", "aa_def", function() return cfg.aa_state_sel == "On peek" end)

    local sLag = tAA:new_section("Fake lag", "Right")
    toggle(sLag, "fl", "Fake lag", false)
    combo(sLag, "fl_mode", "Fake lag mode", { "Adaptive", "Static", "Random", "Fluctuate" }, "Adaptive", "fl")
    slider(sLag, "fl_limit", "Fake lag limit", 1, 14, 10, "t", "fl")
    toggle(sLag, "fl_cut", "Cut lag on target", true, "fl")

    local sRes = tRage:new_section("Resolver", "Left")
    toggle(sRes, "res", "Resolver", true)
    choice(sRes, "res_mode", "Resolver mode", { "Default", "Adaptive" }, "Default", "res")
    toggle(sRes, "fast_res", "Fast resolving", false, "res")
    toggle(sRes, "res_anim", "Read their animstate", true, "res")
    toggle(sRes, "res_pitchdesync", "Pitch desync", false, "res")
    toggle(sRes, "res_log_miss", "Log resolver misses", false, "res")
    button(sRes, "res_reset", "Clear resolver memory", "res")
    local sHistory = tRage:new_section("Target history", "Left")
    toggle(sHistory, "dorm", "Dormant aimbot", false, "res")
    slider(sHistory, "dorm_hold", "Dormant hold", 1, 10, 4, "s", "dorm")
    if Config.Backtrack.detect() then
        toggle(sHistory, "bt_native", "Native Backtrack", false)
    else
        label(sHistory, "bt_unavailable", "Native Backtrack unavailable")
    end

    local sAcc = tRage:new_section("Accuracy", "Right")
    toggle(sAcc, "lethal", "Lethal logic", false)
    toggle(sAcc, "peek", "Peek damage / hitchance override", false)
    keybind(sAcc, "peek_key", "Peek override key", "Hold", "peek")
    slider(sAcc, "peek_dmg", "Peek minimum damage", 1, 100, 10, "hp", "peek")
    slider(sAcc, "peek_hc", "Peek hitchance", 1, 100, 35, "%", "peek")
    toggle(sAcc, "airhc", "Airborne hitchance", false)
    slider(sAcc, "airhc_val", "Hitchance while airborne", 1, 100, 75, "%", "airhc")
    toggle(sAcc, "nshc", "No-scope hitchance", false)
    slider(sAcc, "nshc_val", "Hitchance without scope", 1, 100, 70, "%", "nshc")
    toggle(sAcc, "crouch", "Crouch assist", false)
    slider(sAcc, "crouch_val", "Hitchance vs crouched", 1, 100, 65, "%", "crouch")
    toggle(sAcc, "adapthc", "Adaptive hitchance scaling", false)
    toggle(sAcc, "spread_guard", "Spread guard", true)
    toggle(sAcc, "dmg", "Damage override", false)
    slider(sAcc, "dmg_val", "Damage override value", 1, 100, 10, "hp", "dmg")
    keybind(sAcc, "dmg_key", "Damage override key", "Toggle", "dmg")
    keybind(sAcc, "fbaim", "Force body aim", "Toggle")
    keybind(sAcc, "fsafe", "Force safe point", "Toggle")

    -- Visuals: панели отдельно от оверлеев, эффекты отдельно от мира.
    local sHud = tVis:new_section("Panels", "Left")
    toggle(sHud, "wm", "Watermark", true)
    toggle(sHud, "ind", "Indicators", true)
    toggle(sHud, "island", "Dynamic island bar", true)
    toggle(sHud, "logs", "Hit log panel", true)
    toggle(sHud, "stats", "Statistics panel", false)
    toggle(sHud, "thud", "Target info panel", false)
    toggle(sHud, "kb", "Keybind list", true)
    toggle(sHud, "kb_cheat", "Show internal binds", true, "kb")

    local sOver = tVis:new_section("Overlays", "Left")
    toggle(sOver, "dmgnum", "Damage numbers", false)
    toggle(sOver, "arrows", "Anti-aim arrows", false)
    toggle(sOver, "xhair", "Sniper crosshair", false)
    toggle(sOver, "xhair_follow", "Crosshair follows target", true, "xhair")
    toggle(sOver, "lowhp", "Low health warning", false)

    local sFx = tVis:new_section("Effects", "Right")
    toggle(sFx, "kfx", "Kill effect", true)
    combo(sFx, "kfx_mode", "Kill effect style",
        { "Ascend", "Shockwave", "Pillar", "Helix", "Burst", "Lightning", "Tornado", "Nova", "Random" }, "Ascend", "kfx")
    toggle(sFx, "hfx", "Hit effect", false)
    combo(sFx, "hfx_mode", "Hit effect style", { "Spark", "Ring", "Cross" }, "Spark", "hfx")
    toggle(sFx, "jump", "Jump circle", true)
    combo(sFx, "jump_style", "Jump circle style", { "Glow", "Double", "Ripple", "Vortex", "Pulse" }, "Glow", "jump")
    toggle(sFx, "jump_land", "Landing circle", true, "jump")
    toggle(sFx, "steps", "Step rings", false)
    slider(sFx, "fx_lift", "Ring height offset", -3, 8, 3, "st", "jump")
    slider(sFx, "jump_vy", "Jump detect velocity", 10, 40, 20, "v", "jump")

    local sWorld = tVis:new_section("World", "Right")
    toggle(sWorld, "hat", "China hat", false)
    combo(sWorld, "hat_style", "Hat style", { "Cone", "Disc", "Halo" }, "Cone", "hat")
    combo(sWorld, "hat_color", "Hat color", { "Theme", "Rainbow", "Pulse" }, "Theme", "hat")
    slider(sWorld, "hat_radius", "Hat radius", 8, 30, 15, "", "hat")
    slider(sWorld, "hat_height", "Hat height", 3, 18, 7, "", "hat")
    slider(sWorld, "hat_op", "Hat opacity", 10, 100, 55, "%", "hat")
    toggle(sWorld, "grenade_trajectory", "Grenade trajectory", false)
    slider(sWorld, "grenade_he_radius", "HE area radius (estimate)", 1, 60, 18, "st", "grenade_trajectory")
    slider(sWorld, "grenade_fire_radius", "Molotov area radius (estimate)", 1, 40, 10, "st", "grenade_trajectory")
    toggle(sWorld, "traj", "Trajectory prediction", false)
    slider(sWorld, "traj_ticks", "Prediction ticks", 4, 32, 16, "t", "traj")

    -- Misc: чат и облако разделены, звук и логи — в правой колонке.
    local sChat = tMisc:new_section("Chat", "Left")
    toggle(sChat, "chat_cmd", "Chat command listener", false)
    textbox(sChat, "chat_prefix", "Chat command prefix", ".", ".", "chat_cmd")
    toggle(sChat, "kill_say", "Kill message", false)
    textbox(sChat, "kill_text", "Kill message text", "{name} {hp} {weapon}", "gg {name}", "kill_say")
    toggle(sChat, "chat_auto", "Auto chat message", false)
    textbox(sChat, "chat_text", "Auto message text", "message", "", "chat_auto")
    slider(sChat, "chat_every", "Auto message interval", 5, 300, 60, "s", "chat_auto")
    toggle(sChat, "ctag", "Clantag", true)
    textbox(sChat, "ctag_text", "Clantag text", "tag", "PHOBIA", "ctag")
    combo(sChat, "ctag_mode", "Clantag animation", { "Static", "Marquee", "Typewriter", "Custom frames" }, "Marquee", "ctag")
    slider(sChat, "ctag_speed", "Clantag speed", 5, 100, 35, "", "ctag")

    local sHook = tMisc:new_section("Webhook", "Left")
    toggle(sHook, "webhook", "Kill webhook", false)
    textbox(sHook, "webhook_url", "Webhook URL", "https://...", "", "webhook")

    local names = soundNames()
    local sSound = tMisc:new_section("Sounds", "Right")
    toggle(sSound, "sound", "Hit sound", false)
    combo(sSound, "sound_name", "Hit sound type", names, pick(names, "skeet"), "sound")
    toggle(sSound, "ksound", "Kill sound", false)
    combo(sSound, "ksound_name", "Kill sound type", names, pick(names, "bell"), "ksound")

    local sLog = tMisc:new_section("Logs & debug", "Right")
    toggle(sLog, "conlog", "Console logs", true)
    toggle(sLog, "hurtlog", "Damage taken log", false)
    toggle(sLog, "log_chat", "Chat activity log", false)
    toggle(sLog, "log_res", "Resolver trace in console", false)
end
end

local Rage = {
    lethalThr = 0, wepName = "", wepAt = 0, bodyDmg = {}, bodyN = {},
    hc = nil, md = nil, baseMd = nil, mdTick = 0, resample = false,
    force = nil, fb = false, fs = false, optic = false, noscope = false,
}

Webhook = { at = 0, sent = 0 }

do
local PK = {
    phase = "idle", origin = nil, dest = nil, destEyeY = nil, floorY = nil,
    eyeH = 4.5, target = nil, hitPoint = nil, hitDmg = 0, pred = false,
    lastGoodPos = nil, lastGoodOrigin = nil, job = nil, brakeUntil = 0,
    deadline = 0, arrivedAt = nil, lost = 0, stuckAt = nil, outStuckAt = nil,
    fired = false, firstShotAt = nil, retreatAt = 0, teleported = false,
    dmgForce = nil, waitReason = nil, kw = false, ka = false, ks = false, kd = false,
    vim = nil, vimTried = false, prevPos = nil, prevAt = 0, velX = 0, velZ = 0,
    wsOk = false, rayP = nil, prioP = nil,
}
Rage.aiPeekState = PK

local function hVec(v) return Vector3.new(v.X, 0, v.Z) end
local function hLen(v) local x, z = v.X, v.Z return math_sqrt(x * x + z * z) end
local function hUnit(v)
    local m = hLen(v)
    if m < 0.001 then return Vector3.new(0, 0, -1) end
    return Vector3.new(v.X / m, 0, v.Z / m)
end

local function camVectors()
    local cf = nil
    pcall(function() cf = workspace.CurrentCamera.CFrame end)
    if cf == nil then return nil, nil, nil end
    local okL, look = pcall(function() return cf.LookVector end)
    local okP, pos = pcall(function() return cf.Position end)
    if not okL or look == nil or not isVec(look) then return nil, nil, nil end
    local lookH = hUnit(look)
    local rightH = Vector3.new(-lookH.Z, 0, lookH.X)
    return lookH, rightH, (okP and isVec(pos)) and pos or nil
end

local function charFilter()
    local list = {}
    local lp = entity.get_local_player()
    if lp ~= nil then
        local okC, ch = pcall(function() return lp.Character end)
        if okC and ch ~= nil then list[#list + 1] = ch end
    end
    if get_enemies ~= nil then
        local okL, enemies = pcall(get_enemies)
        if okL and type(enemies) == "table" then
            for i = 1, #enemies do
                local inf = get_info(enemies[i])
                if type(inf) == "table" and (inf.character or inf.model) ~= nil then
                    list[#list + 1] = inf.character or inf.model
                end
            end
        end
    end
    return list
end

local function wsRay(from, dirVec)
    local now = clock()
    if PK.rayP == nil or (PK.rayP ~= false and now >= (PK.rayAt or 0)) then
        PK.rayAt = now + 1.0
        local okP, rp = pcall(function()
            local p = RaycastParams.new()
            p.FilterType = Enum.RaycastFilterType.Exclude
            p.FilterDescendantsInstances = charFilter()
            return p
        end)
        PK.rayP = (okP and rp) or false
    end
    if PK.rayP == false then return nil, false end
    local ok, res = pcall(function() return workspace:Raycast(from, dirVec, PK.rayP) end)
    if not ok then PK.rayP = false return nil, false end
    PK.wsOk = true
    return res, true
end

local function losClear(from, to)
    local d = to - from
    if d.Magnitude < 0.05 then return true end
    local hit, okR = wsRay(from, d)
    if okR then
        if hit == nil then return true end
        local okH, hp = pcall(function() return hit.Position end)
        if okH and hp ~= nil and isVec(hp) then return (hp - to).Magnitude <= 0.8 end
        return false
    end
    if traceLib ~= nil then
        local okT, f = pcall(traceLib.line, from, to)
        if okT and type(f) == "number" then return f >= 0.99 end
    end
    return nil
end

local function tracePath(fromFeet, candFeet)
    local floorY = candFeet.Y
    local hit, okR = wsRay(Vector3.new(candFeet.X, candFeet.Y + 4.5, candFeet.Z), Vector3.new(0, -9.5, 0))
    if okR then
        if hit == nil then return false, nil, false end
        local okH, hp = pcall(function() return hit.Position end)
        if not okH or hp == nil or not isVec(hp) then return false, nil, false end
        floorY = hp.Y
        local base = PK.floorY or fromFeet.Y
        if math_abs(floorY - base) > 4.5 then return false, nil, false end
    end
    local delta = hVec(candFeet - fromFeet)
    local dist = delta.Magnitude
    if dist > 0.2 then
        local base = PK.floorY or fromFeet.Y
        local slope = Vector3.new(delta.X, floorY - base, delta.Z)
        local heights = { 1.85, 3.6 }
        for hi = 1, 2 do
            local from = Vector3.new(fromFeet.X, base + heights[hi], fromFeet.Z)
            local c = losClear(from, from + slope)
            if c == false then return false, nil, true end
        end
        if dist > 0.6 then
            local inv = 1 / dist
            local px, pz = -delta.Z * inv * 0.45, delta.X * inv * 0.45
            local from1 = Vector3.new(fromFeet.X + px, base + 2.4, fromFeet.Z + pz)
            local from2 = Vector3.new(fromFeet.X - px, base + 2.4, fromFeet.Z - pz)
            if losClear(from1, from1 + slope) == false then return false, nil, true end
            if losClear(from2, from2 + slope) == false then return false, nil, true end
        end
    end
    return true, floorY, false
end

local getVel = has(entity, "get_player_velocity") and entity.get_player_velocity or nil

local function collectTargets(origin)
    local out = {}
    if get_enemies == nil then return out end
    local okL, enemies = pcall(get_enemies)
    if not okL or type(enemies) ~= "table" then return out end
    local lookH, _, camPos = camVectors()
    local eyeRef = camPos or origin
    local predict = cfg.ai_peek_predict == true
    local currentTarget = nil
    if has(rage, "get_target") then
        local okT, tgt = pcall(rage.get_target)
        if okT then currentTarget = tgt end
    end
    local horizon = 0
    if predict then
        local lat = 0.04
        if has(client, "latency") then
            local okLa, v = pcall(client.latency)
            if okLa and type(v) == "number" then lat = v end
        end
        horizon = lat * 0.5 + 0.14
        if horizon < 0.08 then horizon = 0.08 elseif horizon > 0.28 then horizon = 0.28 end
    end
    for i = 1, #enemies do
        local p = enemies[i]
        if p ~= nil then
            local inf = get_info(p)
            if type(inf) == "table" and inf.is_alive ~= false and (inf.health or 100) > 0 then
                local okH, head = pcall(get_hitbox, p, "head")
                if okH and head ~= nil and isVec(head) then
                    local dist = (head - origin).Magnitude
                    if dist > 1 and dist <= 260 then
                        local _, chest = pcall(get_hitbox, p, "chest")
                        local _, pelvis = pcall(get_hitbox, p, "pelvis")
                        local vel = Vector3.new(0, 0, 0)
                        if getVel ~= nil then
                            local okV, v = pcall(getVel, p)
                            if okV and v ~= nil and isVec(v) then vel = v end
                        end
                        local rayDist = dist
                        if lookH ~= nil then
                            local rel = head - eyeRef
                            local along = rel:Dot(lookH)
                            local perp = (rel - lookH * math_max(0, along)).Magnitude
                            rayDist = perp
                            if along < 0 then rayDist = rayDist + 200 end
                        end
                        if currentTarget ~= nil and (currentTarget == p
                            or (type(currentTarget) == "table" and currentTarget.player == p)) then
                            rayDist = rayDist - 120
                        end
                        local shift = Vector3.new(0, 0, 0)
                        if predict and horizon > 0 then
                            local hv = hVec(vel)
                            if hv.Magnitude >= 3.5 or math_abs(vel.Y) >= 4 then
                                shift = Vector3.new(hv.X * horizon, 0, hv.Z * horizon)
                                if shift.Magnitude > 7.5 then shift = shift.Unit * 7.5 end
                            end
                        end
                        out[#out + 1] = {
                            p = p, hp = inf.health or 100, vel = vel,
                            rawHead = head, head = head + shift,
                            chest = (chest ~= nil and isVec(chest)) and chest or nil,
                            predChest = (chest ~= nil and isVec(chest)) and (chest + shift) or nil,
                            pelvis = (pelvis ~= nil and isVec(pelvis)) and pelvis or nil,
                            moving = shift.Magnitude > 0.55, rayDist = rayDist,
                        }
                    end
                end
            end
        end
    end
    table.sort(out, function(a, b) return a.rayDist < b.rayDist end)
    return out
end

local function selectCandidate(eye, targets)
    local minDmg = cfg.ai_peek_dmg or 15
    local predict = cfg.ai_peek_predict == true
    local bestScore, bestT, bestAim, bestPred = 0, nil, nil, false
    local n = #targets
    if n > 5 then n = 5 end
    for i = 1, n do
        local t = targets[i]
        local sc, aim, pred = 0, t.rawHead, false
        if losClear(eye, t.rawHead) == true then
            sc = 100
        else
            local rel = hVec(t.rawHead - eye)
            local side = Vector3.new(1, 0, 0)
            if rel.Magnitude > 0.01 then side = hUnit(Vector3.new(-rel.Z, 0, rel.X)) end
            local probes = { t.rawHead + Vector3.new(0, 0.58, 0), t.rawHead + side * 0.55, t.rawHead - side * 0.55 }
            for k = 1, 3 do
                if losClear(eye, probes[k]) == true then sc, aim = 100, probes[k] break end
            end
            if sc < minDmg and predict and t.moving then
                if losClear(eye, t.head) == true then
                    sc, aim, pred = 100, t.head, true
                elseif losClear(eye, t.head + Vector3.new(0, 0.5, 0)) == true then
                    sc, aim, pred = 100, t.head + Vector3.new(0, 0.5, 0), true
                end
            end
        end
        if sc < minDmg and not (sc > 0 and sc >= t.hp) and has(rage, "get_damage") then
            -- Only consider body positions with an individually lethal estimate.
            for _, part in ipairs({ "chest", "pelvis" }) do
                local pos = part == "chest" and t.chest or t.pelvis
                if pos ~= nil and losClear(eye, pos) == true then
                    local okD, dmg = pcall(rage.get_damage, eye, t.p, part)
                    if okD and type(dmg) == "number" and dmg >= t.hp + 1 then
                        sc, aim, pred = dmg, pos, false
                        break
                    end
                end
            end
        end
        if (sc >= minDmg or (sc > 0 and sc >= t.hp)) and sc > bestScore then
            bestScore, bestT, bestAim, bestPred = sc, t, aim, pred
        end
    end
    return bestScore, bestT, bestAim, bestPred
end

local function wallbangDamage(eye, t)
    if cfg.ai_peek_wallbang == false then return 0, nil end
    if not has(rage, "get_damage") then return 0, nil end
    local minDmg = cfg.ai_peek_dmg or 15
    local best, aim = 0, t.rawHead
    local okD, d = pcall(rage.get_damage, eye, t.p, "head")
    if okD and type(d) == "number" and d > best then best, aim = d, t.rawHead end
    if best < minDmg and not (best > 0 and best >= t.hp) then
        for _, part in ipairs({ "chest", "pelvis" }) do
            local pos = part == "chest" and t.chest or t.pelvis
            if pos ~= nil then
                local okC, dc = pcall(rage.get_damage, eye, t.p, part)
                if okC and type(dc) == "number" and dc >= t.hp + 1 and dc > best then
                    best, aim = dc, pos
                end
            end
        end
    end
    return best, aim
end

local function finishCandidate(origin, dir, candFeet, dist, floorY, target, aim, pred, job, isWb, score)
    local minDmg = cfg.ai_peek_dmg or 15
    local dest, destFloor, destAim, destPred, destScore = candFeet, floorY, aim, pred, score
    if not isWb and cfg.ai_peek_refine == true and dist > 0.75 then
        local step = job and job.step or 1
        local lo = dist <= 1.01 and 0.25 or math_max(0.4, dist - step)
        local hi = dist
        for _ = 1, 3 do
            local mid = (lo + hi) * 0.5
            local pos = origin + dir * mid
            local okP, fl = tracePath(origin, pos)
            if okP then
                local sc2, t2, aim2, pred2 = selectCandidate(Vector3.new(pos.X, fl + PK.eyeH, pos.Z), job.enemies)
                if t2 ~= nil and (sc2 >= minDmg or (sc2 > 0 and sc2 >= t2.hp)) then
                    hi, dest, destFloor, destAim, destPred, destScore = mid, pos, fl, aim2, pred2, sc2
                    target = t2
                else
                    lo = mid
                end
            else
                lo = mid
            end
        end
    end
    local maxD = job and job.maxD or (cfg.ai_peek_range or 12)
    local ext = math_min(maxD, dist + 0.52)
    if ext > dist + 0.05 then
        local pos = origin + dir * ext
        local okP, fl = tracePath(origin, pos)
        if okP then
            local eye = Vector3.new(pos.X, fl + PK.eyeH, pos.Z)
            if isWb then
                local dw, aimW = wallbangDamage(eye, target)
                if dw >= minDmg or (dw > 0 and dw >= target.hp) then
                    dest, destFloor, destAim, destScore = pos, fl, aimW, dw
                end
            else
                local sc2, t2, aim2, pred2 = selectCandidate(eye, job.enemies)
                if t2 ~= nil and (sc2 >= minDmg or (sc2 > 0 and sc2 >= t2.hp)) then
                    dest, destFloor, destAim, destPred, destScore, target = pos, fl, aim2, pred2, sc2, t2
                end
            end
        end
    end
    return dest, target, destAim, destFloor + PK.eyeH, destPred, destScore
end

local function updateScan(origin, now)
    local job = PK.job
    if job == nil or job.done or (now - job.startedAt) >= 0.14 then
        if job ~= nil and job.done and now < job.restartAt then return nil end
        local targets = collectTargets(origin)
        if #targets == 0 then
            PK.job = nil
            PK.waitReason = "NO TARGET"
            return nil
        end
        PK.waitReason = nil
        local range = cfg.ai_peek_range or 12
        if range < 3 then range = 3 elseif range > 22 then range = 22 end
        if PK.lastGoodPos ~= nil and PK.lastGoodOrigin ~= nil
            and hLen(PK.lastGoodOrigin - origin) <= 0.8 then
            local dGood = hLen(PK.lastGoodPos - origin)
            if dGood >= 0.4 and dGood <= range + 0.35 then
                local okP, fl = tracePath(origin, PK.lastGoodPos)
                if okP then
                    local eye = Vector3.new(PK.lastGoodPos.X, fl + PK.eyeH, PK.lastGoodPos.Z)
                    local sc, t, aim, pred = selectCandidate(eye, targets)
                    if t ~= nil then
                        PK.job = nil
                        return PK.lastGoodPos, t, aim, fl + PK.eyeH, pred, sc
                    end
                    if cfg.ai_peek_wallbang ~= false and targets[1] ~= nil then
                        local dw, aimW = wallbangDamage(eye, targets[1])
                        if dw >= (cfg.ai_peek_dmg or 15) or (dw > 0 and dw >= targets[1].hp) then
                            PK.job = nil
                            return PK.lastGoodPos, targets[1], aimW, fl + PK.eyeH, false, dw
                        end
                    end
                end
            end
        end
        local lookH, rightH = camVectors()
        if rightH == nil then return nil end
        local fwdH = lookH
        local rel = hVec(targets[1].rawHead - origin)
        local sR = rel:Dot(rightH) >= 0 and 1 or -1
        local sF = rel:Dot(fwdH) >= 0 and 1 or -1
        local tR, aR = rightH * sR, rightH * -sR
        local tF, aF = fwdH * sF, fwdH * -sF
        local dirs
        if cfg.ai_peek_radial ~= false then
            dirs = { tR, aR, hUnit(tR + tF), hUnit(aR + tF), hUnit(tR + aF), hUnit(aR + aF), tF, aF }
        else
            dirs = { tR, aR }
        end
        local step = cfg.ai_peek_step or 1
        if step < 1 then step = 1 elseif step > 4 then step = 4 end
        local dists = {}
        if step == 1 and range >= 1 then dists[1] = 0.75 elseif range >= 1 then dists[1] = 1.0 end
        local dd = step
        while dd <= range do dists[#dists + 1] = dd dd = dd + step end
        if #dists == 0 or dists[#dists] < range - 0.25 then dists[#dists + 1] = range end
        job = {
            enemies = targets, dirs = dirs, dists = dists, blockedDir = {},
            standCache = {}, maxD = range, step = step,
            dIdx = 1, dirIdx = 1, pass = 1, startedAt = now, done = false, restartAt = 0,
        }
        PK.job = job
    end
    local wbOn = cfg.ai_peek_wallbang ~= false and has(rage, "get_damage")
    local t0 = clock()
    local checks, wbChecks = 0, 0
    while not job.done and checks < 40 and (clock() - t0) < 0.0038 do
        if job.pass == 2 and wbChecks >= 5 then break end
        local dI, dirI = job.dIdx, job.dirIdx
        local dist = job.dists[dI]
        local dir = job.dirs[dirI]
        job.dirIdx = dirI + 1
        if job.dirIdx > #job.dirs then
            job.dirIdx = 1
            job.dIdx = dI + 1
            if job.dIdx > #job.dists then
                if job.pass == 1 and wbOn and job.enemies[1] ~= nil then
                    job.pass = 2
                    job.dIdx = (job.dists[1] == 1.0 and #job.dists > 1) and 2 or 1
                    job.dirIdx = 1
                else
                    job.done = true
                    job.restartAt = now + 0.002
                end
            end
        end
        if not job.blockedDir[dirI] then
            local ckey = dI * 16 + dirI
            local cached = job.standCache[ckey]
            local okP, candFeet, floorY = false, nil, nil
            if cached == nil then
                candFeet = origin + dir * dist
                local blocked
                okP, floorY, blocked = tracePath(origin, candFeet)
                if blocked then
                    job.blockedDir[dirI] = true
                    job.standCache[ckey] = false
                elseif okP then
                    job.standCache[ckey] = { candFeet, floorY }
                else
                    job.standCache[ckey] = false
                end
            elseif cached then
                okP, candFeet, floorY = true, cached[1], cached[2]
            end
            if okP then
                checks = checks + 1
                local eye = Vector3.new(candFeet.X, floorY + PK.eyeH, candFeet.Z)
                if job.pass == 1 then
                    local sc, t, aim, pred = selectCandidate(eye, job.enemies)
                    if t ~= nil then
                        PK.job = nil
                        return finishCandidate(origin, dir, candFeet, dist, floorY, t, aim, pred, job, false, sc)
                    end
                elseif dist >= 2 or dI == #job.dists then
                    wbChecks = wbChecks + 1
                    local nE = #job.enemies
                    if nE > 3 then nE = 3 end
                    for ei = 1, nE do
                        local t = job.enemies[ei]
                        local dw, aimW = wallbangDamage(eye, t)
                        if dw >= (cfg.ai_peek_dmg or 15) or (dw > 0 and dw >= t.hp) then
                            PK.job = nil
                            return finishCandidate(origin, dir, candFeet, dist, floorY, t, aimW, false, job, true, dw)
                        end
                    end
                end
            end
        end
    end
    return nil
end

local function setKey(code, down)
    local okV = false
    if not PK.vimTried then
        PK.vimTried = true
        pcall(function()
            local vim = game:GetService("VirtualInputManager")
            if vim ~= nil and vim.SendKeyEvent ~= nil then PK.vim = vim end
        end)
    end
    if PK.vim ~= nil then
        okV = pcall(function()
            PK.vim:SendKeyEvent(down, Enum.KeyCode[code], false, game)
        end)
    end
    if not okV then
        if down then
            if type(keypress) == "function" then pcall(keypress, code) end
        else
            if type(keyrelease) == "function" then pcall(keyrelease, code) end
        end
    end
end

local function setKeys(w, a, s, d)
    if w ~= PK.kw then PK.kw = w setKey("W", w) end
    if a ~= PK.ka then PK.ka = a setKey("A", a) end
    if s ~= PK.ks then PK.ks = s setKey("S", s) end
    if d ~= PK.kd then PK.kd = d setKey("D", d) end
end

local function releaseKeys() setKeys(false, false, false, false) end

local function steer(now, feet, dest, arriveR, isReturn)
    local delta = hVec(dest - feet)
    local dist = delta.Magnitude
    local lookH, rightH = camVectors()
    if rightH == nil then releaseKeys() return true end
    local velH = Vector3.new(PK.velX, 0, PK.velZ)
    local speed = velH.Magnitude
    if dist <= arriveR then
        if isReturn then
            if speed > 3.2 then
                local vu = velH.Unit
                local vr, vf = vu:Dot(rightH), vu:Dot(lookH)
                local uR = math_abs(vf) > 0.30 * math_abs(vr)
                local uF = math_abs(vr) > 0.30 * math_abs(vf)
                setKeys(uR and vf <= 0, uF and vr > 0, uR and vf > 0, uF and vr <= 0)
                return false
            end
            releaseKeys()
            return true
        end
        if speed <= 1.8 then PK.brakeUntil = 0 releaseKeys() return true end
        if cfg.ai_peek_brake ~= false and speed > 2.4 and PK.brakeUntil == 0 then
            PK.brakeUntil = now + 0.055
        end
        if now < PK.brakeUntil and speed > 0.5 then
            local vu = velH.Unit
            local vr, vf = vu:Dot(rightH), vu:Dot(lookH)
            local uR = math_abs(vf) > 0.45 * math_abs(vr)
            local uF = math_abs(vr) > 0.45 * math_abs(vf)
            setKeys(uR and vf <= 0, uF and vr > 0, uR and vf > 0, uF and vr <= 0)
            return false
        end
        releaseKeys()
        return true
    end
    PK.brakeUntil = 0
    if not isReturn then
        local toward = 0
        if dist > 0.01 and speed > 0 then toward = velH:Dot(delta.Unit) end
        if cfg.ai_peek_brake ~= false and toward > 6 then
            local zone = arriveR + math_min(math_max(toward * 0.042, 0), 0.75)
            if dist <= zone then
                local vu = velH.Unit
                local vr, vf = vu:Dot(rightH), vu:Dot(lookH)
                local uR = math_abs(vf) > 0.40 * math_abs(vr)
                local uF = math_abs(vr) > 0.40 * math_abs(vf)
                setKeys(uR and vf <= 0, uF and vr > 0, uR and vf > 0, uF and vr <= 0)
                return false
            end
        end
    end
    if isReturn and dist < 1.2 and speed > 10.5 then
        local vu = velH.Unit
        local vr, vf = vu:Dot(rightH), vu:Dot(lookH)
        local uR = math_abs(vf) > 0.35 * math_abs(vr)
        local uF = math_abs(vr) > 0.35 * math_abs(vf)
        setKeys(uR and vf <= 0, uF and vr > 0, uR and vf > 0, uF and vr <= 0)
        return false
    end
    local dirU = delta.Unit
    local dr, df = dirU:Dot(rightH), dirU:Dot(lookH)
    local ratio = (isReturn and dist < 2.2) and 0.22 or 0.35
    local uL = math_abs(df) > ratio * math_abs(dr)
    local uR2 = math_abs(dr) > ratio * math_abs(df)
    setKeys(uL and df > 0, uR2 and dr <= 0, uL and df <= 0, uR2 and dr > 0)
    return false
end

local function setPrio(p)
    if PK.prioP == p then return end
    if PK.prioP ~= nil and plist_set ~= nil then
        pcall(plist_set, PK.prioP, "High priority", false)
    end
    PK.prioP = p
    if p ~= nil and plist_set ~= nil then
        pcall(plist_set, p, "High priority", true)
    end
end

local function toIdle()
    setPrio(nil)
    PK.phase = "idle"
    PK.origin, PK.dest, PK.destEyeY = nil, nil, nil
    PK.target, PK.hitPoint, PK.hitDmg, PK.pred = nil, nil, 0, false
    PK.fired, PK.firstShotAt = false, nil
    PK.brakeUntil, PK.lost, PK.stuckAt, PK.outStuckAt, PK.arrivedAt = 0, 0, nil, nil, nil
    PK.job, PK.waitReason, PK.dmgForce = nil, nil, nil
    PK.lastGoodPos, PK.lastGoodOrigin = nil, nil
    releaseKeys()
end

local function toReturn(now, feet)
    setPrio(nil)
    PK.dmgForce = nil
    PK.phase = "return"
    PK.retreatAt = now
    -- Optional packet release on retreat; this is not a teleport or a shift.
    if cfg.peek_flush == true and has(aa, "unchoke") then
        local shouldFlush = true
        if has(aa, "is_fake_lag_choking") then
            local okC, choking = pcall(aa.is_fake_lag_choking)
            shouldFlush = okC and choking == true
        end
        if shouldFlush then
            local okF = pcall(aa.unchoke)
            if okF then PK.flushes = (PK.flushes or 0) + 1 end
        end
    end
    PK.teleported = false
    PK.brakeUntil, PK.stuckAt, PK.outStuckAt, PK.arrivedAt = 0, nil, nil, nil
    local back = feet ~= nil and PK.origin ~= nil and hLen(feet - PK.origin) or 6
    PK.deadline = now + math_max(1.25, back / 8 + 0.65)
end

local function feetOf(lp)
    local okP, origin = pcall(get_hitbox, lp, "pelvis")
    if okP and origin ~= nil and isVec(origin) then return origin end
    local fx, fy, fz = Me.feet(clock())
    if fx == nil then return nil end
    return Vector3.new(fx, fy, fz)
end

local function trackVel(feet, now)
    if PK.prevPos ~= nil and now > PK.prevAt then
        local dt = now - PK.prevAt
        if dt > 0.001 and dt < 0.5 then
            PK.velX = (feet.X - PK.prevPos.X) / dt
            PK.velZ = (feet.Z - PK.prevPos.Z) / dt
        end
    end
    PK.prevPos, PK.prevAt = feet, now
end

local function applyPeekDamage()
    local want = cfg.ai_peek_dmg or 15
    local t = PK.target
    if t ~= nil then
        local inf = get_info(t)
        local hp = type(inf) == "table" and inf.health or nil
        if type(hp) == "number" and hp > 0 and hp < want then want = math_ceil(hp) end
    end
    PK.dmgForce = want
end

function Rage.aiPeekStop()
    if PK.phase ~= "idle" then toIdle() else releaseKeys() end
end

function Rage.aiPeekShot()
    if PK.phase ~= "out" then return end
    local now = clock()
    local waitDt = cfg.ai_peek_waitdt == true and has(rage, "is_dt_active") and has(rage, "is_dt_shifting")
    if waitDt then
        local okA, act = pcall(rage.is_dt_active)
        local okS, sh = pcall(rage.is_dt_shifting)
        if okA and act == true and okS and sh == true and PK.firstShotAt == nil then
            PK.firstShotAt = now
            return
        end
    end
    PK.fired = true
end

function Rage.aiPeekTick()
    if cfg.ai_peek ~= true then
        if PK.phase ~= "idle" then toIdle() end
        return
    end
    local now = clock()
    local held = Bind.ai_peek_key == true
    if not held then PK.rearm = false end
    if PK.phase == "idle" and (PK.rearm or not held) then return end
    local lp = entity and entity.get_local_player and entity.get_local_player()
    if lp == nil or get_hitbox == nil then
        if PK.phase ~= "idle" then toIdle() end
        return
    end
    local feet = feetOf(lp)
    if feet == nil then
        if PK.phase ~= "idle" then toIdle() end
        return
    end
    trackVel(feet, now)
    if PK.phase == "idle" or PK.floorY == nil then
        PK.floorY = feet.Y
        local okH, head = pcall(get_hitbox, lp, "head")
        if okH and head ~= nil and isVec(head) then
            local eh = head.Y - feet.Y
            if eh > 2.2 and eh < 5.5 then PK.eyeH = eh end
        end
    end

    if PK.phase == "idle" then
        if not held then return end
        PK.origin = feet
        PK.floorY = feet.Y
        PK.phase = "scan"
        PK.fired, PK.firstShotAt, PK.lost = false, nil, 0
        PK.arrivedAt, PK.stuckAt, PK.outStuckAt = nil, nil, nil
        PK.job = nil
    end

    if PK.phase == "scan" then
        if not held then toIdle() return end
        if hLen(feet - PK.origin) > 1.0 then
            toReturn(now, feet)
            return
        end
        if PK.floorY == nil or hLen(feet - PK.origin) > 0.25 then PK.floorY = feet.Y end
        local dest, t, aim, eyeY, pred, score = updateScan(PK.origin, now)
        if dest ~= nil and t ~= nil then
            PK.dest, PK.destEyeY = dest, eyeY
            PK.lastGoodPos, PK.lastGoodOrigin = dest, PK.origin
            PK.target, PK.hitPoint, PK.hitDmg, PK.pred = t.p, aim, score, pred == true
            PK.markAt = now
            PK.phase = "out"
            PK.deadline = now + math_max(0.90, hLen(dest - feet) / 12 + 0.42)
            PK.lost, PK.arrivedAt = 0, nil
            setPrio(t.p)
            applyPeekDamage()
            steer(now, feet, dest, 0.55, false)
        end
        return
    end

    if PK.phase == "out" then
        if PK.firstShotAt ~= nil and not PK.fired and (now - PK.firstShotAt) >= 0.09 then
            PK.fired = true
        end
        local bail = not held or PK.fired
        local tAlive = false
        if PK.target ~= nil then
            local inf = get_info(PK.target)
            if type(inf) == "table" and inf.is_alive ~= false and (inf.health or 100) > 0 then
                tAlive = true
                local okH, head = pcall(get_hitbox, PK.target, "head")
                if okH and head ~= nil and isVec(head) and PK.hitPoint ~= nil then
                    if hLen(head - PK.hitPoint) > 0.1 and PK.pred ~= true then
                        PK.hitPoint = head
                    end
                end
            end
        end
        if not tAlive then bail = true end
        if PK.arrivedAt == nil then
            local spd = math_sqrt(PK.velX * PK.velX + PK.velZ * PK.velZ)
            if spd < 1.2 and hLen(PK.dest - feet) > 0.9 then
                PK.outStuckAt = PK.outStuckAt or now
                if (now - PK.outStuckAt) > 0.18 then bail = true end
            else
                PK.outStuckAt = nil
            end
        end
        if bail or now >= PK.deadline then
            toReturn(now, feet)
            steer(now, feet, PK.origin, 0.42, true)
            return
        end
        local arrived = steer(now, feet, PK.dest, 0.55, false)
        if arrived then
            PK.arrivedAt = PK.arrivedAt or now
            local isRageTgt = false
            if has(rage, "get_target") then
                local okT, tgt = pcall(rage.get_target)
                if okT and tgt ~= nil then
                    isRageTgt = tgt == PK.target or (type(tgt) == "table" and tgt.player == PK.target)
                end
            end
            PK.deadline = math_min(PK.deadline, PK.arrivedAt + (isRageTgt and 0.34 or 0.26))
        end
        return
    end

    if PK.phase == "return" then
        local spd = math_sqrt(PK.velX * PK.velX + PK.velZ * PK.velZ)
        if spd < 0.8 and hLen(PK.origin - feet) > 0.5 then
            PK.stuckAt = PK.stuckAt or now
        else
            PK.stuckAt = nil
        end
        local failed = now >= PK.deadline or (PK.stuckAt ~= nil and (now - PK.stuckAt) > 0.26)
        local arrived = false
        if not failed then arrived = steer(now, feet, PK.origin, 0.42, true) end
        if failed then
            PK.rearm = held
            toIdle()
        elseif arrived then
            if held then
                PK.phase = "scan"
                -- Keep the activation position fixed while the key is held.
                PK.floorY = PK.origin.Y
                PK.fired, PK.firstShotAt, PK.lost = false, nil, 0
                PK.arrivedAt, PK.stuckAt, PK.outStuckAt = nil, nil, nil
                PK.job = nil
                releaseKeys()
            else
                toIdle()
            end
        end
        return
    end
end
end
local Net = {}
do
    local ok, h = pcall(function() return http end)
    if ok and type(h) == "table" and type(h.json_decode) == "function" then
        Net.json = h
    end
end
do
    local ok, h = pcall(function() return http_get end)
    if ok and type(h) == "function" and Net.json == nil then
        Net.get = h
    end
end
do
    local ok, r = pcall(function() return request end)
    if ok and type(r) == "function" then
        Net.req = r
    else
        ok, r = pcall(function() return http_request end)
        if ok and type(r) == "function" then Net.req = r end
    end
end
if client ~= nil and type(client) == "table" and type(client.request) == "function" then
    Net.creq = client.request
end
if Net.req ~= nil or Net.creq ~= nil or Net.json ~= nil or Net.get ~= nil then
    Net.ready = true
end

function Net.okBody(res)
    if type(res) == "string" then return true, res end
    if type(res) == "table" then
        if res.Success == true or res.success == true then
            return true, res.Body or res.body
        end
        if res.success == false or res.Success == false then
            return false, tostring(res.status or res.StatusCode or res.message or "request failed")
        end
        if type(res.body) == "string" then return true, res.body end
    end
    return false, "bad response"
end

function Net.post(url, body, timeout)
    local ms = timeout or 8000
    local head = {["Content-Type"] = "application/json"}
    if Net.req ~= nil then
        local ok, res = pcall(Net.req, {Url = url, Method = "POST", Body = body, Headers = head, Timeout = ms})
        if ok then
            local good, txt = Net.okBody(res)
            if good then return true, txt end
        end
    end
    if Net.creq ~= nil then
        local ok, res = pcall(Net.creq, {Url = url, Method = "POST", Body = body, Headers = head, Timeout = ms})
        if ok then
            local good, txt = Net.okBody(res)
            if good then return true, txt end
        end
    end
    if Net.json ~= nil and type(Net.json.post) == "function" then
        local ok, res = pcall(Net.json.post, url, body, {timeout = ms, headers = head})
        if ok then
            local good, txt = Net.okBody(res)
            if good then return true, txt end
        end
    end
    return false, "http unavailable"
end

function Net.encode(t)
    if Net.json ~= nil and type(Net.json.json_encode) == "function" then
        local ok, txt = pcall(Net.json.json_encode, t)
        if ok and type(txt) == "string" then return txt end
    end
    local parts = {}
    for k, v in pairs(t) do
        if type(v) == "boolean" or type(v) == "number" then
            parts[#parts + 1] = tostring(k) .. "=" .. tostring(v)
        end
    end
    return "?" .. table_concat(parts, "&")
end

Clantag = { sig = nil, on = false, at = 0, fails = 0, applied = 0 }
function Clantag.lib()
    local ok, lib = pcall(function() return clantag end)
    if ok and type(lib) == "table" and type(lib.set) == "function" then return lib end
    if type(client) == "table" and type(client.set_clantag) == "function" then
        return {
            set = function(t, a, sp) return client.set_clantag(t, a, sp) end,
            reset = function()
                if type(client.reset_clantag) == "function" then client.reset_clantag() end
            end,
        }
    end
    return nil
end

function Clantag.frames(text)
    local frames = {}
    local n = #text
    for i = 1, n do frames[#frames + 1] = text:sub(1, i) end
    frames[#frames + 1] = text
    for i = n - 1, 1, -1 do frames[#frames + 1] = text:sub(1, i) end
    if #frames == 0 then frames[1] = text end
    return frames
end

function Clantag.poll(now)
    local C = Clantag
    if now < C.at then return end
    C.at = now + 0.3
    local lib = Clantag.lib()
    if lib == nil then return end
    if not cfg.ctag then
        if C.on then
            C.on = false
            C.sig = nil
            pcall(lib.reset)
        end
        return
    end
    local text = cfg.ctag_text
    if type(text) ~= "string" or text == "" then text = "PHOBIA" end
    local mode = cfg.ctag_mode or "Marquee"
    local speed = (type(cfg.ctag_speed) == "number" and cfg.ctag_speed or 35) / 100
    if speed < 0.05 then speed = 0.05 elseif speed > 5 then speed = 5 end
    local sig = text .. "|" .. mode .. "|" .. tostring(speed)
    if sig == C.sig then return end
    C.sig = sig
    C.on = true
    local ok
    if mode == "Custom frames" and type(lib.set_frames) == "function" then
        ok = pcall(lib.set_frames, Clantag.frames(text), speed)
    elseif mode == "Static" then
        ok = pcall(lib.set, text, "static", speed)
    elseif mode == "Typewriter" then
        ok = pcall(lib.set, text, "typewriter", speed)
    else
        ok = pcall(lib.set, text, "marquee", speed)
    end
    if ok then
        C.applied = C.applied + 1
    else
        C.fails = C.fails + 1
        C.sig = nil
        C.at = now + 2
    end
end

local Resolver = {
    states = {}, bySlot = {}, byName = {},
    live = {}, liveN = 0, lastTick = 0,
    vis = false, wepOn = false,
    target = nil, stride = 1, cost = 0, active = false,
    hits = 0, misses = 0,
    animOK = get_anim ~= nil, animFails = 0,
    canRInfo = has(rage, "get_resolver_info"), rInfoUsed = 0,
    angleMode = 0, angleSame = 0,
    legitOK = true, legitHit = 0, legitMiss = 0,
    dirty = false, saveAt = 0,
}
local Shots = { pool = {}, byId = {}, cursor = 0, size = 32, ids = false }
local Stats = { shots = 0, hits = 0, miss = 0, head = 0, kills = 0, rmiss = 0, dealt = 0, taken = 0, dirty = true }
Chat.stats = Stats
local Arms = {
    on = get_hitbox ~= nil, ok = false, sign = 1, shift = 0, fails = 0,
    truth = { { 0, 0, 0 }, { 0, 0, 0 }, sign = 1, shift = 0, n = 0, r = 0 },
    feet = { { 0, 0, 0 }, { 0, 0, 0 }, sign = 1, shift = 0, n = 0, r = 0 },
}
Config.EV = {}
local isHead, isBody, readEvent, targetName, get
do
local Keys = { cache = {}, n = 0 }
local K_FORCE, K_YAW, K_OFF = "Force body yaw", "Force body yaw value", "Override yaw offset"
local K_PF, K_PV = "Force pitch", "Force pitch value"
local K_BAIM, K_SAFE = "Override prefer body aim", "Override safe point"

local function readUserId(p) return p.UserId end
local function readName(p)
    if get_name ~= nil then
        local ok, n = pcall(get_name, p)
        if ok and type(n) == "string" then return n end
    end
    return p.Name
end

local function keyOf(p)
    if p == nil then return nil end
    local tp = type(p)
    if tp == "number" or tp == "string" then return p end
    local k = Keys.cache[p]
    if k ~= nil then return k end
    local ok, id = pcall(readUserId, p)
    if ok and type(id) == "number" and id > 0 then k = id else k = p end
    if Keys.n > 256 then
        Keys.cache = {}
        Keys.n = 0
    end
    Keys.cache[p] = k
    Keys.n = Keys.n + 1
    return k
end
function Resolver.fromTarget(t)
    if t == nil then return nil end
    local R = Resolver
    local s = R.states[keyOf(t)]
    if s ~= nil then return s end
    local tp = type(t)
    if tp == "number" then
        return R.bySlot[t]
    elseif tp == "string" then
        s = R.byName[t]
        if s == nil then
            local n = tonumber(t)
            if n ~= nil then s = R.bySlot[n] end
        end
        return s
    end
    return nil
end

local function newState(key, player, now)
    local s = {
        key = key, player = player, name = nil, slot = nil,
        alive = false, life = 0, seen = 0, seenAt = 0, seenFull = -99, fullFlip = false, infoAt = -1000,
        yaw = 0, lby = 0, ref = 0, pitch = 0, hp = 100, ctx = 1,
        lastSample = 0, prevYaw = nil, lastSign = 0, f1 = -1000, f2 = -1000, f3 = -1000,
        hn = 0, hi = 0, sumC = 0, sumS = 0,
        hc = {}, hs = {}, hb = {}, hv = {}, pbc = { 0, 0, 0 }, pbs = { 0, 0, 0 },
        duck = false, duckT = 0, duckN = 0, fdUntil = 0,
        suspectUntil = 0, legitMiss = 0,
        rev = { 0, 0, 0, 0 },
        streak = 0, pin = 0, pinUntil = 0,
        hyp = 0, ang = 0, jitter = false, legit = true, fd = false, flick = false, lethal = false,
        misses = 0, lastMiss = 0, baimUntil = 0, baim = false, safe = false,
        saved = nil, refreshAt = 0,
        aForce = false, aYaw = nil, aPF = false, aPV = nil, aBaim = nil, aSafe = nil,
        pos = nil, wep = nil, foot = 3, sizeAt = 0,
        spread = 0, hcBonus = 0, crouch = false, arms = nil,
        ctxMiss = { 0, 0, 0, 0 },
        jitSince = 0, jitSeen = 0, jitConf = false, pHist = {}, pMed = 0,
        sig = nil, sigAt = 0, sigLock = nil,
        nMem = nil, nBucket = nil, nTag = nil, nPrevEye = nil,
        dormant = false, freshAt = -1000, dormPrio = false,
    }
    for i = 1, 16 do
        s.hc[i] = 0
        s.hs[i] = 0
        s.hb[i] = 2
        s.hv[i] = 0
    end
    return s
end

local function resetHistory(s)
    s.hn = 0
    s.hi = 0
    s.sumC = 0
    s.sumS = 0
    local c, sum = s.pbc, s.pbs
    c[1] = 0; c[2] = 0; c[3] = 0
    sum[1] = 0; sum[2] = 0; sum[3] = 0
    s.prevYaw = nil
    s.lastSign = 0
    s.f1 = -1000; s.f2 = -1000; s.f3 = -1000
end

local function newLife(s)
    resetHistory(s)
    s.misses = 0
    s.baimUntil = 0
    s.fdUntil = 0
    s.duckN, s.duckT, s.duck, s.fd = 0, 0, false, false
    s.hyp = 0
    s.directOff = nil
    s.directUntil = nil
    s.fastDirect = false
    s.fastHitAt = nil
    s.jitHist = nil
    s.jitN = 0
    s.nPrevEye = nil
    if s.nMem ~= nil then
        for _, m in pairs(s.nMem) do m.cacheTick = -1000 end
    end
    local cm = s.ctxMiss
    for c = 1, 4 do cm[c] = 0 end
end

local function snapshot(s, p)
    local baim, safe = nil, nil
    if plist_get ~= nil then
        local ok, v = pcall(plist_get, p, K_BAIM)
        if ok then baim = v end
        ok, v = pcall(plist_get, p, K_SAFE)
        if ok then safe = v end
    end
    s.saved = { baim, safe }
    s.aBaim = baim
    s.aSafe = safe
end

Contention = nil

function Resolver.writePlist(player, key, value)
    local ok, result = pcall(plist_set, player, key, value)
    if not ok or result == false then
        Resolver.writeFailures = (Resolver.writeFailures or 0) + 1
        return false
    end
    return true
end

-- The engine gives Override yaw priority over Override yaw offset and treats
-- Force body yaw value as relative unless an absolute flag is set. Both modes
-- therefore write the resolved world yaw to the explicit absolute key.
function Resolver.fastYawSet(s, p, yaw)
    if s == nil or plist_get == nil or type(yaw) ~= "number" then return false end
    -- Fast path: the key is ours and the value is unchanged, so the engine read
    -- is pointless. The drift check now runs on a timer instead of every tick,
    -- which removes one native round trip per target per tick.
    if s.fastYawOwned and s.fastYawLast == yaw then return true end
    local now = Resolver.now or 0
    if (not s.fastYawOwned) or now >= (s.fastYawReadAt or 0) then
        local ok, current = pcall(plist_get, p, "Override yaw")
        if not ok then return false end
        if not s.fastYawOwned then
            s.fastYawSaved = current
        elseif current ~= s.fastYawLast then
            -- Preserve an intervening external edit when we reassert our value.
            s.fastYawSaved = current
        end
        s.fastYawReadAt = now + 0.35
        if current == yaw then
            s.fastYawOwned, s.fastYawLast = true, yaw
            return true
        end
    end
    if not Resolver.writePlist(p, "Override yaw", yaw) then return false end
    s.fastYawOwned, s.fastYawLast = true, yaw
    return true
end

function Resolver.fastYawRestore(s, p)
    if s == nil or not s.fastYawOwned then return end
    if p ~= nil and plist_get ~= nil then
        local ok, current = pcall(plist_get, p, "Override yaw")
        if ok and current == s.fastYawLast then
            Resolver.writePlist(p, "Override yaw", s.fastYawSaved)
        end
    end
    s.fastYawOwned, s.fastYawLast, s.fastYawSaved = false, nil, nil
end

local function applyOverrides(s, p, force, ang, pf, pv, baim, safe, now, isTarget)
    if s.saved == nil then snapshot(s, p) end
    if not force then
        Resolver.fastYawRestore(s, p)
        if Resolver.ownP == p and Resolver.ownLife == s.life then
            Resolver.ownP, Resolver.ownKey, Resolver.ownYaw, Resolver.ownLife = nil, nil, nil, nil
        end
    end
    local refresh = now >= s.refreshAt
    if refresh then s.refreshAt = now + (s.aForce and 1.6 or 0.45) + math_random() * 0.1 end

    if force then
        local lead = 0
        if isTarget and not s.jitter and not s.fd and not s.defActive
            and s.yawVel ~= nil and math_abs(s.yawVel) > 0.4 then
            -- Avoid adding a large second extrapolation on top of solver lead.
            lead = clamp(s.yawVel * (Resolver.leadTicks or 2), -8, 8)
        end
        local y = math_floor((ang + lead) * 0.5 + 0.5) * 2
        s.writeLead = lead
        if s.aYaw ~= y or refresh then Resolver.verify(p, s, y, now) end
        local first = refresh or not s.aForce
        if first then
            plist_set(p, K_OFF, 0)
            if Contention.claim ~= nil then Contention.claim(p) end
        end
        local write = first
        if not write then
            local last = s.aYaw
            if last == nil then
                write = true
            elseif last ~= y then
                if isTarget then
                    write = true
                else
                    local d = (y - last + 180) % 360 - 180
                    write = d >= 6 or d <= -6
                end
            end
        end
        if write then
            if Resolver.writePlist(p, K_YAW, y) then s.aYaw = y end
        end
        if isTarget and s.aYaw == y then
            Resolver.liveYaw = y
            Resolver.ownP = p
            Resolver.ownKey = s.key
            Resolver.ownYaw = y
            Resolver.ownLife = s.life
        end
        if first then
            if Resolver.writePlist(p, K_FORCE, true) then s.aForce = true end
        end
        Resolver.fastYawSet(s, p, y)
    elseif s.aForce then
        if Resolver.writePlist(p, K_FORCE, false) then
            s.aForce = false
            s.aYaw = nil
            s.writeLead = 0
        end
    end

    if pf then
        local v = math_floor(pv + 0.5)
        if refresh or s.aPV ~= v then
            if Resolver.writePlist(p, K_PV, v) then s.aPV = v end
        end
        if refresh or not s.aPF then
            if Resolver.writePlist(p, K_PF, true) then s.aPF = true end
        end
    elseif s.aPF then
        if Resolver.writePlist(p, K_PF, false) then
            s.aPF = false
            s.aPV = nil
        end
    end

    local saved = s.saved
    -- Suppress an existing per-player force-body preference while the
    -- resolver owns the target policy; restore it when released.
    local bv = (cfg.res == true and "Off") or (baim and "Force" or saved[1])
    if s.aBaim ~= bv or (refresh and baim) then
        if Resolver.writePlist(p, K_BAIM, bv) then s.aBaim = bv end
    end
    local sv = safe and "Force" or saved[2]
    if s.aSafe ~= sv or (refresh and safe) then
        if Resolver.writePlist(p, K_SAFE, sv) then s.aSafe = sv end
    end
end

local function release(s)
    local saved = s.saved
    local p = s.player
    Resolver.fastYawRestore(s, p)
    if saved == nil then
        if s.pd ~= nil and p ~= nil and API3.resetpp ~= nil then pcall(API3.resetpp, p) end
        s.pd = nil
        return
    end
    -- reset_player clears yaw as well as pitch; clear pitch only when owned.
    if (s.aPF or s.pd ~= nil) and API3.resetpp ~= nil and p ~= nil then pcall(API3.resetpp, p) end
    s.pd = nil
    if s.aForce then pcall(plist_set, p, K_FORCE, false) end
    if s.dormPrio then
        s.dormPrio = false
        if p ~= nil then pcall(plist_set, p, "High priority", false) end
    end
    s.dormant = false
    if s.aPF then pcall(plist_set, p, K_PF, false) end
    if s.aBaim ~= saved[1] then
        local ok, current = pcall(plist_get, p, K_BAIM)
        if ok and current == s.aBaim then pcall(plist_set, p, K_BAIM, saved[1]) end
    end
    if s.aSafe ~= saved[2] then pcall(plist_set, p, K_SAFE, saved[2]) end
    s.saved = nil
    s.aForce = false
    s.aYaw = nil
    s.aPF = false
    s.aPV = nil
    s.aBaim = nil
    s.aSafe = nil
    s.hyp = 0
    s.baim = false
    s.safe = false
end

local function refreshIdentity(s, p, name, tickN)
    local R = Resolver
    s.infoAt = tickN
    if type(name) ~= "string" then
        local ok, n = pcall(readName, p)
        if ok and type(n) == "string" then name = n end
    end
    if type(name) == "string" and name ~= s.name then
        if s.name ~= nil and R.byName[s.name] == s then R.byName[s.name] = nil end
        s.name = name
        R.byName[name] = s
    end
    if get_slot ~= nil then
        local ok, slot = pcall(get_slot, p)
        if ok and type(slot) == "number" and slot ~= s.slot then
            if s.slot ~= nil and R.bySlot[s.slot] == s then R.bySlot[s.slot] = nil end
            s.slot = slot
            R.bySlot[slot] = s
        end
    end
end

local function getInfo(p, s, now, isTarget)
    if isTarget or s == nil then return get_info(p) end
    local snap = s.snap
    if snap ~= nil and now - (s.snapAt or 0) < 0.05 then
        if s.duckNow ~= nil and s.snapDuck ~= nil and s.duckNow ~= s.snapDuck then
            snap = nil
        else
            return snap
        end
    end
    local info = get_info(p)
    s.snap = info
    s.snapAt = now
    s.snapDuck = info ~= nil and info.is_crouching == true or nil
    return info
end

local function headDelta(p, pos)
    local head = get_hitbox(p, "head")
    return head.Y - pos.Y
end

local function armsAxis(p)
    local l = get_hitbox(p, "left_arm")
    local r = get_hitbox(p, "right_arm")
    if l == nil or r == nil then return nil end
    local dx, dz = r.X - l.X, r.Z - l.Z
    if dx * dx + dz * dz < 0.04 then return nil end
    return math.deg(math_atan2(dz, dx))
end

local function armsFit(acc, axis, yaw)
    local best, bestR = 1, -1
    for k = 1, 2 do
        local sg = k == 1 and 1 or -1
        local a = math.rad(yaw - sg * axis)
        local t = acc[k]
        t[1] = t[1] * 0.995 + math_cos(a)
        t[2] = t[2] * 0.995 + math_sin(a)
        t[3] = t[3] * 0.995 + 1
        local r = math.sqrt(t[1] * t[1] + t[2] * t[2]) / t[3]
        if r > bestR then
            best = k
            bestR = r
        end
    end
    local t = acc[best]
    acc.sign = best == 1 and 1 or -1
    acc.shift = math.deg(math_atan2(t[2], t[1]))
    acc.n = t[3]
    acc.r = bestR
    local A = Arms
    local use = nil
    if A.truth.n >= 10 and A.truth.r >= 0.6 then
        use = A.truth
    elseif A.feet.n >= 25 and A.feet.r >= 0.6 then
        use = A.feet
    end
    if use ~= nil then
        A.ok = true
        A.sign = use.sign
        A.shift = use.shift
    else
        A.ok = false
    end
end

-- =====================================================================
-- Belief core v2 (Phobia resolver)
-- Goals: zero allocation on the hot path, LUT based kernels instead of
-- transcendant calls inside the per-bin loop, cross-player learning keyed
-- by the enemy AA signature, deterministic brute-force ladder after a miss
-- and sticky bin selection so the chosen angle stops flapping.
-- Public surface is unchanged: NB_* tables, nModel, nTeach, nSolve,
-- altModel, altTeach, altSolve, nGlobal, nBins, nSolved, nHits.
-- =====================================================================
local NB_BINS = { -84, -75, -64, -56, -46, -35, -24, -12, 0, 12, 24, 35, 46, 56, 64, 75, 84 }
local NB_N = #NB_BINS
local math_exp, math_log = math.exp, math.log
local NB_LN = math_log(NB_N)

local NB_K_NOTCH, NB_K_S9, NB_K_S11, NB_K_S14 = 1, 2, 3, 4
local NB_K_S16, NB_K_S18, NB_K_S22, NB_K_S24 = 5, 6, 7, 8
local NB_SIGMA = { 5.5, 9, 11, 14, 16, 18, 22, 24 }
local NB_GS, NB_CUT = {}, {}
for k = 1, #NB_SIGMA do
    local sig = NB_SIGMA[k]
    local inv = 1 / (2 * sig * sig)
    local t, cut = {}, 180
    for d = 0, 180 do
        local v = math_exp(-(d * d) * inv)
        t[d + 1] = v
        if cut == 180 and v < 0.0015 then cut = d end
    end
    NB_GS[k] = t
    NB_CUT[k] = cut
end

local NB_PRIOR = {}
for i = 1, NB_N do
    local a = math_abs(NB_BINS[i])
    if a >= 46 then NB_PRIOR[i] = 0.05 elseif a == 0 then NB_PRIOR[i] = 0.05 else NB_PRIOR[i] = 0.0 end
end

-- Scratch buffers. The engine drives one tick chain and one paint chain, so a
-- single set of buffers is safe here and removes two 17 slot tables per solve.
local SB_BEL, SB_P, SB_SEQ = {}, {}, {}
for i = 1, NB_N do SB_BEL[i] = 0 SB_P[i] = 0 end
for i = 1, 32 do SB_SEQ[i] = 0 end

local function nbNotFD(bucket)
    return string_sub(bucket, 1, 2) ~= "FD"
end

local function nbAddKernel(bel, center, coef, k)
    if coef == 0 or center ~= center or center == nil then return end
    local gs, cut = NB_GS[k], NB_CUT[k]
    for i = 1, NB_N do
        local d = NB_BINS[i] - center
        if d < 0 then d = -d end
        if d <= cut then
            bel[i] = bel[i] + coef * gs[math_floor(d + 0.5) + 1]
        end
    end
end

local function nbAddSide(bel, side, coef, minMag)
    if side == 0 or coef == 0 or side == nil then return end
    for i = 1, NB_N do
        local ang = NB_BINS[i]
        local a = ang < 0 and -ang or ang
        if ang * side > 0 and a >= minMag then bel[i] = bel[i] + coef end
    end
end

local function nbNearest(off)
    local nb, nd = 9, 1e9
    for i = 1, NB_N do
        local d = math_abs(NB_BINS[i] - off)
        if d < nd then nd, nb = d, i end
    end
    return nb, nd
end

-- ---------------------------------------------------------------------
-- Signature memory: one belief ladder per enemy AA signature, shared by
-- every player. A fresh enemy that uses an AA we already fought starts
-- from that knowledge instead of from a flat prior.
-- ---------------------------------------------------------------------
-- Memory key. Side and jitter alone are too coarse: an 84 degree step AA and a
-- 35 degree one share a signature, and the shared memory then drags every new
-- enemy towards the previous magnitude. Quantising the magnitude keeps transfer
-- inside the same AA family.
local function sigKeyOf(s, dd)
    local base = s.sig
    if base == nil then base = "?" end
    local mag = dd and math_abs(dd) or 0
    local q = math_floor(mag / 8 + 0.5)
    if q > 11 then q = 11 end
    return base .. "|" .. q
end

local SIG_MEM, SIG_N, SIG_CAP = {}, 0, 48
-- Reused evidence table handed to nSolve/altSolve. Building it inline used to
-- allocate one table per target per tick.
local SIGS = { dd = nil, tw = nil, animOff = nil, torsoOff = nil, yawDelta = 0,
    speed = 0, inAir = false, defensive = false, rSide = 0, flipSide = 0,
    jitter = false, peekSide = 0, wallSide = 0, maxGap = nil, lbyWin = false }
local function sigMem(key)
    local m = SIG_MEM[key]
    if m ~= nil then return m end
    if SIG_N >= SIG_CAP then
        local worstK, worstV = nil, 1e18
        for k, v in pairs(SIG_MEM) do
            local w = (v.n or 0)
            if w < worstV then worstV, worstK = w, k end
        end
        if worstK ~= nil then
            SIG_MEM[worstK] = nil
            SIG_N = SIG_N - 1
        end
    end
    local lp = {}
    for i = 1, NB_N do lp[i] = NB_PRIOR[i] end
    m = { lp = lp, n = 0, hit = 0, last = 0 }
    SIG_MEM[key] = m
    SIG_N = SIG_N + 1
    return m
end
Resolver.sigMem = sigMem

local function nRenorm(logP)
    local mx = -1e9
    for i = 1, NB_N do
        local v = logP[i]
        if v > mx then mx = v end
    end
    if mx > 6 then
        for i = 1, NB_N do logP[i] = logP[i] - mx end
    end
end

local function nBump(logP, off, amp, k)
    local gs, cut = NB_GS[k], NB_CUT[k]
    for i = 1, NB_N do
        local d = NB_BINS[i] - off
        if d < 0 then d = -d end
        if d <= cut then
            local v = logP[i] + amp * gs[math_floor(d + 0.5) + 1]
            if v > 30 then v = 30 elseif v < -30 then v = -30 end
            logP[i] = v
        end
    end
    nRenorm(logP)
end

Resolver.nBins = NB_BINS
Resolver.nGlobal = {}
for i = 1, NB_N do Resolver.nGlobal[i] = 0 end

-- The session prior used to drift without bound: every miss subtracted from it
-- and nothing ever pulled it back, so after a few minutes of play it was a
-- hundred points deep and outvoted the current enemy. Decay plus a hard clamp
-- keeps it a prior instead of a grudge.
local function nbSettleGlobal()
    local g = Resolver.nGlobal
    for i = 1, NB_N do
        local v = (g[i] or 0) * 0.985
        if v > 2.5 then v = 2.5 elseif v < -2.5 then v = -2.5 end
        g[i] = v
    end
end
Resolver.nSettle = nbSettleGlobal
Resolver.nSolved = 0
Resolver.nHits = 0

local function nModel(s, bucket)
    local mem = s.nMem
    if mem == nil then
        mem = {}
        s.nMem = mem
    end
    local m = mem[bucket]
    if m ~= nil then return m end
    local lp = {}
    local g = Resolver.nGlobal
    local seed = nil
    if s.sig ~= nil then seed = SIG_MEM[s.sig .. "|" .. ((s.sigMagQ ~= nil) and s.sigMagQ or 0)] end
    local seedW = 0
    if seed ~= nil and (seed.n or 0) >= 3 then
        seedW = math_min(0.55, (seed.n or 0) / 20)
    end
    for i = 1, NB_N do
        local v = NB_PRIOR[i]
        if seedW > 0 then
            -- Long term memory is a hint. Left unbounded it outweighed the
            -- engine measurement and kept pulling new enemies to the offset
            -- that dominated the previous fight or the previous session.
            local sd = seed.lp[i] * seedW
            if sd > 0.90 then sd = 0.90 elseif sd < -0.90 then sd = -0.90 end
            v = v + sd
        end
        local sc = 0.25 * (g[i] or 0)
        if sc > 0.20 then sc = 0.20 elseif sc < -0.20 then sc = -0.20 end
        lp[i] = v + sc
    end
    m = {
        logP = lp, stayCnt = 2.0, flipCnt = 1.0, lastSide = 0, lastDecayTick = 0,
        cacheTick = -1000, cacheDef = nil, cacheDeg = 0, cacheConf = 0,
        n = 0, tried = {}, triedAt = {}, ban = {}, strk = 0, hit = 0, miss = 0,
    }
    mem[bucket] = m
    return m
end
Resolver.nModel = nModel

function Resolver.nTeach(s, bucket, off, hit, headW)
    if Guard.tripped then return end
    if s == nil or type(off) ~= "number" or off ~= off then return end
    local m = nModel(s, bucket)
    m.cacheTick = -1000
    m.n = m.n + 1
    local nb = nbNearest(off)
    m.tried[nb] = m.n
    m.triedAt[nb] = Resolver.tickN or 0
    m.lastOff = off
    local sigKey = sigKeyOf(s, off)
    m.sig = s.sig
    local sm = sigMem(sigKey)
    s.sigMemKey = sigKey
    local spread = nbNotFD(bucket)
    if hit then
        m.strk = 0
        m.consecMiss = 0
        m.hit = m.hit + 1
        local w = headW
        nBump(m.logP, off, 3.2 * w, NB_K_S9)
        if spread then nBump(Resolver.nGlobal, off, 1.4 * w, NB_K_S11) end
        if spread and s.nMem ~= nil then
            for b2, m2 in pairs(s.nMem) do
                if b2 ~= bucket and nbNotFD(b2) and not string_find(b2, "+", 1, true)
                    and not string_find(b2, "-", 1, true) then
                    m2.cacheTick = -1000
                    nBump(m2.logP, off, 1.1 * w, NB_K_S11)
                end
            end
        end
        if sm ~= nil then
            sm.n = sm.n + 1
            sm.hit = sm.hit + 1
            nBump(sm.lp, off, 2.6 * w, NB_K_S11)
        end
        nbSettleGlobal()
        if w >= 1 then
            m.goodOff = off
            m.goodAt = Resolver.tickN or 0
        end
        local side = (off > 8 and 1) or (off < -8 and -1) or 0
        if side ~= 0 and w >= 1 then
            if m.lastSide ~= 0 then
                if side ~= m.lastSide then m.flipCnt = math_min(20, m.flipCnt + 1.2)
                else m.stayCnt = math_min(20, m.stayCnt + 1.0) end
            end
            m.lastSide = side
        end
        return
    end
    m.strk = m.strk + 1
    m.miss = m.miss + 1
    m.consecMiss = (m.consecMiss or 0) + 1
    -- A miss is evidence, not proof: notch the bin, lift the alternatives
    -- that lie clearly outside the tried offset, then ban the bin briefly.
    local gs, cut = NB_GS[NB_K_NOTCH], NB_CUT[NB_K_NOTCH]
    for i = 1, NB_N do
        local d = NB_BINS[i] - off
        if d < 0 then d = -d end
        local notch = 0
        if d <= cut then notch = 3.0 * gs[math_floor(d + 0.5) + 1] end
        local ang = NB_BINS[i]
        local lift = 0
        if (ang * off) > 0 and math_abs(ang) > math_abs(off) + 8 then lift = 0.12
        elseif (ang * off) < 0 and math_abs(ang) >= 35 then lift = 0.10 end
        local v = m.logP[i] - notch + lift
        if v > 30 then v = 30 elseif v < -30 then v = -30 end
        m.logP[i] = v
    end
    nRenorm(m.logP)
    m.ban[nb] = (Resolver.tickN or 0) + 256
    if spread then nBump(Resolver.nGlobal, off, -0.5, NB_K_S22) end
    if spread and s.nMem ~= nil then
        for b2, m2 in pairs(s.nMem) do
            if b2 ~= bucket and nbNotFD(b2) and not string_find(b2, "+", 1, true)
                and not string_find(b2, "-", 1, true) then
                m2.cacheTick = -1000
                nBump(m2.logP, off, -0.8, NB_K_S22)
            end
        end
    end
    if sm ~= nil then
        sm.n = sm.n + 1
        nBump(sm.lp, off, -1.8, NB_K_S11)
    end
    nbSettleGlobal()
end

-- Autocorrelation of the yaw delta stream. Uses the shared scratch buffer so
-- the 32 point sequence no longer allocates, and the caller gates the rate.
local function nPeriodicity(s)
    local cnt = s.nYawCount or 0
    if cnt < 10 then return 0 end
    local hist, head = s.nYawHist, s.nYawIdx
    local seq, energy = SB_SEQ, 0
    for i = 1, cnt do
        local v = hist[((head - cnt + i - 1) % 32) + 1] or 0
        if v < 0 then v = -v end
        seq[i] = v
        energy = energy + v * v
    end
    if energy < 1600 then return 0 end
    local bestLag, bestCorr = 0, 0.58
    local maxLag = 28
    if cnt - 5 < maxLag then maxLag = cnt - 5 end
    for lag = 2, maxLag do
        local dot, nA, nB = 0, 0, 0
        for i = lag + 1, cnt do
            local a, b = seq[i], seq[i - lag]
            dot = dot + a * b
            nA = nA + a * a
            nB = nB + b * b
        end
        local den = math_sqrt(nA * nB)
        if den > 0.001 then
            local corr = dot / den
            if corr > bestCorr then bestCorr, bestLag = corr, lag end
        end
    end
    return bestLag
end

function Resolver.nSolve(s, bucket, sig, tickN)
    if Guard.tripped then return 0 end
    local hist = s.nYawHist
    if hist == nil then
        hist = {}
        s.nYawHist, s.nYawIdx, s.nYawCount = hist, 0, 0
    end
    s.nYawIdx = (s.nYawIdx % 32) + 1
    hist[s.nYawIdx] = sig.yawDelta or 0
    if s.nYawCount < 32 then s.nYawCount = s.nYawCount + 1 end
    local perAge = tickN - (s.nPerTick or -1000)
    if perAge < 0 or perAge >= 24 or s.nYawCount < 12 then
        local np = nPeriodicity(s)
        if np > 0 then
            s.nPeriod = np
            s.nPerMiss = 0
        else
            s.nPerMiss = (s.nPerMiss or 0) + 1
            if s.nPerMiss >= 2 then s.nPeriod = 0 end
        end
        s.nPerTick = tickN
    end
    local period = s.nPeriod or 0
    local key = bucket
    local ddAbs = math_abs(sig.dd or 0)
    if (period > 0 or sig.jitter or (s.flipPeriod ~= nil and s.flipPeriod > 0.08 and s.flipPeriod < 1.5))
        and ddAbs > 14 and not sig.defensive then
        key = bucket .. ((sig.dd or 0) > 0 and "+" or "-")
        if s.nMem ~= nil and s.nMem[key] == nil then
            local base = nModel(s, bucket)
            local seeded = nModel(s, key)
            for i = 1, NB_N do seeded.logP[i] = base.logP[i] end
            seeded.n = base.n
        end
    end
    s.nKey = key
    if s.nLockKey ~= key then
        s.nLockKey = key
        s.nLockIdx = nil
    end
    local m = nModel(s, key)
    if tickN < m.lastDecayTick or tickN - m.lastDecayTick >= 32 then
        m.lastDecayTick = tickN
        for i = 1, NB_N do m.logP[i] = m.logP[i] * 0.98 end
    end
    local age = tickN - m.cacheTick
    local ttl = cfg.fast_res and 1 or ((s.nYawCount or 0) > 1 and 3 or 16)
    if age >= 0 and age < ttl and m.cacheDef == sig.defensive and m.cacheMiss == (s.misses or 0) then
        return m.cacheDeg, m.cacheConf
    end
    Resolver.nSolved = Resolver.nSolved + 1

    local speedRatio = clamp((sig.speed or 0) / 16, 0, 1)
    local effLimit = clamp(84 * (1 - 0.50 * speedRatio), 24, 84)
    if sig.inAir then
        effLimit = effLimit * 0.82
    elseif bucket == "DUCK" then
        effLimit = clamp(effLimit * 1.06, 26, 84)
    end
    local pFlip = m.flipCnt / math_max(0.1, m.stayCnt + m.flipCnt)
    -- The old curve (1 / (1 + n * 2.2)) drove every evidence weight to ~0.05
    -- after a few shots, so a learned model stopped listening to the engine and
    -- only the brute-force fallback could correct it. Slow decay, hard floor.
    local pScale = 1 / (1 + (m.n or 0) * 0.30)
    if pScale < 0.35 then pScale = 0.35 end

    local bel = SB_BEL
    local lim = effLimit + 6
    for i = 1, NB_N do
        local ang = NB_BINS[i]
        local a = ang < 0 and -ang or ang
        local lp = m.logP[i]
        if a > lim then lp = lp - (a - effLimit) * 0.085 end
        if sig.jitter then lp = lp - (a / 84) * 0.2 end
        if sig.defensive then lp = lp - (a / 84) * 0.65 end
        local ban = m.ban[i]
        if ban ~= nil and tickN < ban then lp = lp - 1.2 end
        bel[i] = lp
    end

    -- Evidence. Every branch is hoisted out of the bin loop on purpose: the
    -- old version evaluated all of these 17 times per solve.
    -- dd and the animation offset are measurements, not guesses. They keep a
    -- floor of their own so a long-lived model cannot outvote the engine.
    local hasDD = sig.dd ~= nil and ddAbs > 8 and not sig.defensive
    local dScale = math_max(pScale, 0.75)
    if hasDD then
        local ddc = clamp(sig.dd, -effLimit, effLimit)
        nbAddKernel(bel, ddc, dScale * 0.85, NB_K_S14)
        nbAddKernel(bel, -ddc, dScale * 0.50, NB_K_S18)
        -- Broad shoulder hint only when the reported magnitude is not itself a
        -- shoulder value, and small enough that it cannot outvote the kernel at
        -- the measured bin.
        if ddAbs >= 35 and ddAbs < 72 then
            nbAddSide(bel, sig.dd > 0 and 1 or -1, dScale * 0.22, 75)
        end
    end
    if sig.tw ~= nil and math_abs(sig.tw) > 5 then
        nbAddKernel(bel, clamp(sig.tw, -effLimit, effLimit), math_max(pScale, 0.5) * 0.80, NB_K_S18)
    end
    if sig.animOff ~= nil then
        nbAddKernel(bel, clamp(sig.animOff, -effLimit, effLimit), math_max(pScale, 0.9) * 1.50, NB_K_S16)
    end
    if sig.torsoOff ~= nil and math_abs(sig.torsoOff) > 8 and period > 0 then
        nbAddKernel(bel, clamp(sig.torsoOff * 0.65, -effLimit, effLimit), pScale * 0.35, NB_K_S24)
    end
    if sig.rSide ~= nil then nbAddSide(bel, sig.rSide, pScale * 0.30, 24) end
    if pFlip >= 0.60 and m.lastSide ~= 0 then nbAddSide(bel, -m.lastSide, 0.72 * pFlip, 35) end
    if sig.flipSide ~= nil then nbAddSide(bel, sig.flipSide, pScale * 0.50, 24) end
    if sig.peekSide ~= nil and (sig.speed or 0) > 3 then
        nbAddSide(bel, sig.peekSide, pScale * 0.42, 24)
    end
    if sig.wallSide ~= nil then nbAddSide(bel, sig.wallSide, pScale * 0.50, 24) end
    -- Observed desync magnitude of this player sharpens the shoulders. Step AA
    -- sits on a fixed magnitude far more often than on an arbitrary bin.
    local mg = sig.maxGap
    if mg ~= nil and mg >= 20 and mg <= 88 then
        local sgn = 1
        if sig.dd ~= nil and sig.dd < 0 then sgn = -1
        elseif sig.animOff ~= nil and sig.animOff < 0 then sgn = -1 end
        nbAddKernel(bel, mg * sgn, math_max(pScale, 0.5) * 0.55, NB_K_S14)
        nbAddKernel(bel, -mg * sgn, math_max(pScale, 0.5) * 0.35, NB_K_S14)
    end
    -- Standing still and inside the LBY window: the real yaw is about to snap
    -- to the feet yaw, so small offsets are the ones that actually hit.
    if sig.lbyWin then
        nbAddKernel(bel, 0, 1.15, NB_K_S11)
        nbAddKernel(bel, 12, 0.12, NB_K_S11)
        nbAddKernel(bel, -12, 0.12, NB_K_S11)
    end
    -- Cross-player memory stays a tie breaker. It is applied through the model
    -- prior (see nModel) and only nudges bins here, never outvotes a direct
    -- measurement.
    local sm = SIG_MEM[sigKeyOf(s, sig.dd)]
    if sm ~= nil and (sm.n or 0) >= 3 then
        local w = math_min(1.0, (sm.n or 0) / 12) * 0.18
        for i = 1, NB_N do bel[i] = bel[i] + sm.lp[i] * w end
    end

    local maxLog = -1e9
    for i = 1, NB_N do
        local v = bel[i]
        if v > maxLog then maxLog = v end
    end
    local P, sumP = SB_P, 0
    for i = 1, NB_N do
        local e = (bel[i] - maxLog) * 3.3333333
        if e < -20 then e = -20 end
        local w = math_exp(e)
        P[i] = w
        sumP = sumP + w
    end
    if sumP <= 1e-9 then sumP = 1 end
    local entropy = 0
    for i = 1, NB_N do
        local pi = P[i] / sumP
        if pi > 1e-6 then entropy = entropy - pi * math_log(pi) end
    end
    local conf = clamp((1 - entropy / NB_LN) * 100, 0, 99)

    local bestIdx, bestBel = 9, -1e9
    for i = 1, NB_N do
        if bel[i] > bestBel then bestBel, bestIdx = bel[i], i end
    end

    -- Sticky selection: keep the previous bin while new evidence does not beat
    -- it by a clear margin. Bin flapping between two neighbours is the main
    -- reason a resolver "works" on paper and misses in game.
    local lock = s.nLockIdx
    if lock ~= nil and lock ~= bestIdx and (s.misses or 0) == 0
        and bel[lock] >= bestBel - 0.22 then
        bestIdx = lock
    end

    local tag = "BAYES"
    local chosen = NB_BINS[bestIdx]

    -- Brute force ladder. The engine bans the missed bin for ~4s, so walking
    -- the ordered ladder on every miss guarantees coverage instead of hoping
    -- the posterior moves.
    local bfPick = false
    local unsure = conf < 55 or (m.consecMiss or 0) >= 2
    if (s.misses or 0) > 0 and unsure then
        local ord = s.bfOrder
        if ord == nil then
            ord = {}
            for i = 1, NB_N do ord[i] = i end
            s.bfOrder = ord
            s.bfPos = 1
        end
        if s.bfDirty ~= (s.misses or 0) or s.bfN ~= m.n then
            s.bfDirty = s.misses or 0
            s.bfN = m.n
            for i = 1, NB_N do ord[i] = i end
            for i = 2, NB_N do
                local v = ord[i]
                local j = i - 1
                while j >= 1 and bel[ord[j]] < bel[v] do
                    ord[j + 1] = ord[j]
                    j = j - 1
                end
                ord[j + 1] = v
            end
            s.bfPos = 1
        end
        local pos = s.bfPos or 1
        local pick, pickPos = nil, nil
        for k = 0, NB_N - 1 do
            local idx = ord[(pos + k - 1) % NB_N + 1]
            local ban = m.ban[idx]
            local triedAt = m.triedAt[idx]
            if (ban == nil or tickN >= ban) and (triedAt == nil or tickN - triedAt >= 20) then
                pick, pickPos = idx, (pos + k - 1) % NB_N + 1
                break
            end
        end
        if pick ~= nil then
            bfPick = true
            bestIdx = pick
            chosen = NB_BINS[pick]
            s.bfPos = pickPos % NB_N + 1
            m.triedAt[pick] = tickN
            tag = "BF"
        end
    end
    if not bfPick then
        s.nLockIdx = bestIdx
        -- Sub-bin refinement on the belief curve, then quantise to 1 degree.
        if bestIdx > 1 and bestIdx < NB_N then
            local den = bel[bestIdx - 1] - 2 * bel[bestIdx] + bel[bestIdx + 1]
            if math_abs(den) > 1e-5 then
                local shift = clamp(0.5 * (bel[bestIdx - 1] - bel[bestIdx + 1]) / den, -0.5, 0.5) * 0.3
                if shift ~= 0 then
                    local step = shift >= 0 and (NB_BINS[bestIdx + 1] - chosen) or (chosen - NB_BINS[bestIdx - 1])
                    chosen = chosen + shift * step
                end
            end
        end
        if sig.defensive then tag = "DEF"
        elseif period > 0 then tag = "P" .. period
        elseif pFlip >= 0.60 then tag = "FLIP" end
    end
    chosen = math_floor(clamp(chosen, -84, 84) + 0.5)
    s.nTag = "NEU:" .. tag .. "/" .. math_floor(conf + 0.5) .. "%"
    m.cacheTick, m.cacheDef, m.cacheDeg, m.cacheConf = tickN, sig.defensive, chosen, conf
    m.cacheMiss = s.misses or 0
    return chosen, conf
end

-- ---------------------------------------------------------------------
-- Adaptive ("cheap") solver. Same contract, no per-call tables.
-- ---------------------------------------------------------------------
local ALT_OFF, ALT_SCORE = {}, {}
local function altModel(s, bucket)
    local mem = s.altMem
    if mem == nil then
        mem = {}
        s.altMem = mem
    end
    local m = mem[bucket]
    if m ~= nil then return m end
    m = { off = nil, conf = 0, n = 0, tried = {}, strk = 0 }
    mem[bucket] = m
    return m
end
Resolver.altModel = altModel

function Resolver.altTeach(s, bucket, off, hit, w)
    if Guard.tripped or s == nil or type(off) ~= "number" or off ~= off then return end
    local m = altModel(s, bucket or "STAND")
    m.n = m.n + 1
    if hit then
        if w <= 0 then return end
        m.tried = {}
        m.strk = 0
        if m.off ~= nil and math_abs(wrap180(off - m.off)) <= 12 then
            m.conf = m.conf + 2 * w
        else
            m.off = off
            m.conf = math_max(m.conf, 1) + w
        end
        return
    end
    m.tried[math_floor(off / 5 + 0.5)] = m.n
    m.strk = m.strk + 1
    if m.off ~= nil and math_abs(wrap180(off - m.off)) <= 12 then
        m.conf = m.conf - 2
        if m.conf <= 0 then
            m.off = nil
            m.conf = 0
        end
    end
end

function Resolver.altSolve(s, bucket, sig)
    if Guard.tripped then return 0 end
    local key = bucket
    if sig.jitter and math_abs(sig.dd or 0) > 14 then
        key = bucket .. ((sig.dd or 0) > 0 and "+" or "-")
    end
    s.nKey = key
    local m = altModel(s, key)
    if m.off ~= nil and m.conf >= 3 then
        s.nTag = "ADP:LOCK"
        return math_floor(m.off + 0.5)
    end
    local sgn = (sig.dd or 0) < 0 and -1 or 1
    local n = 0
    local function add(off, score)
        if type(off) ~= "number" then return end
        n = n + 1
        ALT_OFF[n] = clamp(wrap180(off), -84, 84)
        ALT_SCORE[n] = score
    end
    add(sig.animOff, 3.0)
    add(m.off, 1.0 + (m.conf or 0))
    add(sig.dd, 1.6)
    if sig.dd ~= nil then add(-sig.dd, 1.3) end
    add(sig.tw, 1.1)
    if sig.dd ~= nil and math_abs(sig.dd) >= 35 then add(84 * sgn, 1.4) end
    if sig.flipSide ~= nil and sig.flipSide ~= 0 then add(58 * sig.flipSide, 0.8) end
    add(84 * sgn, 0.7)
    add(-84 * sgn, 0.55)
    add(0, 0.45)
    local best, bestScore = 0, -1e9
    for i = 1, n do
        local off = ALT_OFF[i]
        local sc = ALT_SCORE[i]
        local age = m.n - (m.tried[math_floor(off / 5 + 0.5)] or -100)
        if age < 6 then sc = sc - 10 end
        if sig.defensive then sc = sc - math_abs(off) * 0.004 end
        if sc > bestScore then bestScore, best = sc, off end
    end
    s.nTag = "ADP"
    return math_floor(best + 0.5)
end

function Resolver.aaSig(s, dd, jitter, yaw, prev)
    local side = dd >= 8 and "R" or (dd <= -8 and "L" or "C")
    local mag = math_abs(dd)
    local band = mag >= 60 and "W" or (mag >= 30 and "M" or "N")
    return side .. band .. (jitter and "J" or "-")
end

function Resolver.onAAChange(s, now)
    s.fastDirect = false
    s.directOff = nil
    s.directUntil = nil
    -- The ladder and the sticky bin belong to the previous AA. Keeping either
    -- one would keep shooting the old offset at the new AA.
    s.nLockIdx, s.nLockKey = nil, nil
    s.bfPos, s.bfDirty, s.bfN = 1, -1, -1
    if s.nMem ~= nil then
        for _, m in pairs(s.nMem) do
            for i = 1, NB_N do m.logP[i] = m.logP[i] * 0.7 end
            m.cacheTick = -1000
            m.ban = {}
            m.triedAt = {}
        end
    end
end

local function updateEnemy(s, p, now, tickN, isTarget, full, doResolve, lethalThr)
    s.freshAt = now
    if s.dormant then
        s.dormant = false
        if s.dormPrio then
            s.dormPrio = false
            if plist_set ~= nil and p ~= nil then pcall(plist_set, p, "High priority", false) end
        end
    end
    local info = getInfo(p, s, now, isTarget)
    if info == nil or info.is_alive == false then
        s.alive = false
        return
    end
    local hp = info.health
    if type(hp) ~= "number" then hp = 100 end
    if hp <= 0 then
        s.alive = false
        return
    end
    local speed, inAir, duck = info.speed, info.is_in_air, info.is_crouching == true
    s.duckNow = duck
    local dd, tw = info.desync_delta, info.twist_deg
    local yaw, pitch, lby, iname = info.yaw, info.pitch, info.lby, info.name
    local R = Resolver
    Roster.n = Roster.n or 0
    if R.vis then
        s.pos = info.position
        if R.wepOn then s.wep = info.weapon_name end
    end

    if not s.alive then
        s.alive = true
        s.life = s.life + 1
        newLife(s)
    end
    s.hp = hp
    s.crouch = duck
    local idStride = 128 + (s.slot or 0) % 5 * 8
    if tickN - s.infoAt >= idStride then refreshIdentity(s, p, iname, tickN) end

    if R.vis and tickN >= s.sizeAt and get_hitbox ~= nil and s.pos ~= nil then
        s.sizeAt = tickN + 28 + s.life % 8
        local ok, dy = pcall(headDelta, p, s.pos)
        if ok and type(dy) == "number" then
            if dy > 3.2 and dy < 9 then
                s.foot = 0
            elseif dy > 0.3 then
                s.foot = 3
            end
        end
    end

    local body = false
    s.lethal = lethalThr ~= nil and lethalThr > 0 and hp <= lethalThr

    if doResolve and not isTarget and not full and s.hyp ~= 0
        and tickN - (s.fullAt or -9999) < 6 then
        applyOverrides(s, p, not s.legit, s.ang or 0, false, 0, s.baim or false, s.safe or false, now, false)
        return
    end
    if full or isTarget then s.fullAt = tickN end

    if not doResolve then
        s.hyp = 0
        s.legit = true
        s.jitter = false
        s.flick = false
        s.fd = false
        s.baim = body
        s.safe = false
        if body or s.saved ~= nil then applyOverrides(s, p, false, 0, false, 0, body, false, now, isTarget) end
        return
    end

    if R.angleMode ~= 1 then
        local a, b, v = info.pitch, info.yaw, info.lby
        if type(a) ~= "number" and get_angles ~= nil then a, b = get_angles(p) end
        if type(v) ~= "number" and get_lby ~= nil then v = get_lby(p) end
        if R.angleMode == 0 then
            if get_angles == nil or get_lby == nil then
                R.angleMode = 2
            elseif type(a) == "number" and type(b) == "number" and type(v) == "number" and (b > 5 or b < -5) then
                if type(yaw) == "number" and type(pitch) == "number" and type(lby) == "number"
                    and math_abs(a - pitch) < 0.01 and math_abs(b - yaw) < 0.01 and math_abs(v - lby) < 0.01 then
                    R.angleSame = R.angleSame + 1
                    if R.angleSame >= 96 then R.angleMode = 1 end
                else
                    R.angleMode = 2
                end
            end
        end
        if a ~= nil and b ~= nil then
            pitch = a
            yaw = b
        end
        if v ~= nil then lby = v end
    end
    if type(yaw) ~= "number" or type(pitch) ~= "number" or type(lby) ~= "number"
        or yaw - yaw ~= 0 or pitch - pitch ~= 0 or lby - lby ~= 0 then
        s.hyp = 0
        s.legit = true
        s.baim = body
        s.safe = false
        applyOverrides(s, p, false, 0, false, 0, body, false, now, isTarget)
        return
    end
    yaw = (yaw + 180) % 360 - 180
    lby = (lby + 180) % 360 - 180
    local prev = s.prevYaw
    if now - s.lastSample > 0.5 then prev = nil end
    if prev ~= nil then
        local dv = wrap180(yaw - prev)
        if math_abs(dv) < 45 then
            s.yawVel = (s.yawVel or 0) * 0.7 + dv * 0.3
        end
    end
    if pitch > 89 then pitch = 89 elseif pitch < -89 then pitch = -89 end
    if type(speed) ~= "number" then speed = 0 end
    if type(dd) ~= "number" or dd - dd ~= 0 then
        dd = 0
    elseif dd > 86 then
        dd = 86
    elseif dd < -86 then
        dd = -86
    end
    if tw == nil and isTarget and get_twist ~= nil then tw = get_twist(p) end
    if type(tw) ~= "number" or tw - tw ~= 0 then tw = nil end

    local ctx = inAir and 4 or (duck and 3 or (speed > 2 and 2 or 1))
    if now - s.lastSample > 0.5 then resetHistory(s) end
    s.ctx = ctx
    s.lastSample = now

    if prev ~= nil then
        local d = (yaw - prev + 180) % 360 - 180
        if d >= 25 or d <= -25 then
            local sign = d > 0 and 1 or -1
            local last = s.lastSign
            if last ~= 0 and last ~= sign then
                s.f3 = s.f2
                s.f2 = s.f1
                s.f1 = tickN
            end
            s.lastSign = sign
        end
    end
    s.prevYaw = yaw

    local hi = s.hi % 16 + 1
    s.hi = hi
    local rad = math.rad(yaw)
    local c, sn = math_cos(rad), math_sin(rad)
    local b = pitch < -45 and 1 or (pitch > 45 and 3 or 2)
    local hc, hs, hb, hv, pbc, pbs = s.hc, s.hs, s.hb, s.hv, s.pbc, s.pbs
    local hn = s.hn
    if hn == 16 then
        s.sumC = s.sumC - hc[hi]
        s.sumS = s.sumS - hs[hi]
        local ob = hb[hi]
        pbc[ob] = pbc[ob] - 1
        pbs[ob] = pbs[ob] - hv[hi]
    else
        hn = hn + 1
        s.hn = hn
    end
    hc[hi] = c
    hs[hi] = sn
    hb[hi] = b
    hv[hi] = pitch
    local sumC, sumS = s.sumC + c, s.sumS + sn
    s.sumC = sumC
    s.sumS = sumS
    pbc[b] = pbc[b] + 1
    pbs[b] = pbs[b] + pitch
    -- Rolling pitch buffer. The old version shifted 11 elements every tick and
    -- then copied + sorted a fresh table; this keeps a ring and sorts a reused
    -- buffer only when the median is actually consumed.
    local ph = s.pHist
    local pi = (s.pIdx or 0) % 12 + 1
    s.pIdx = pi
    ph[pi] = pitch
    local pn = s.pN or 0
    if pn < 12 then
        pn = pn + 1
        s.pN = pn
    end
    if pn >= 3 and ((isTarget and tickN % 2 == 0) or (tickN + (s.slot or 0)) % 4 == 0) then
        local tmp = s.pTmp
        if tmp == nil then
            tmp = {}
            s.pTmp = tmp
        end
        for i = 1, pn do tmp[i] = ph[i] end
        for i = 2, pn do
            local v = tmp[i]
            local j = i - 1
            while j >= 1 and tmp[j] > v do
                tmp[j + 1] = tmp[j]
                j = j - 1
            end
            tmp[j + 1] = v
        end
        if pn % 2 == 1 then
            s.pMed = tmp[(pn + 1) / 2]
        else
            s.pMed = (tmp[pn / 2] + tmp[pn / 2 + 1]) * 0.5
        end
    end

    local jitter = tickN - s.f3 <= 20
    if jitter then
        if s.jitSince == 0 then s.jitSince = now end
        s.jitSeen = now
        if now - s.jitSince >= 0.08 then s.jitConf = true end
    else
        s.jitSince = 0
        if now - s.jitSeen > 0.15 then s.jitConf = false end
    end
    local ref = yaw
    if jitter and sumC * sumC + sumS * sumS > 0.01 then
        ref = math.deg(math_atan2(sumS, sumC))
    end

    if duck ~= s.duck then
        s.duck = duck
        if s.duckN == 0 or now < s.duckT or now - s.duckT > 1.2 then
            s.duckT = now
            s.duckN = 1
        else
            s.duckN = s.duckN + 1
            if s.duckN >= 3 then
                s.fdUntil = now + 1.5
                s.duckT = now
                s.duckN = 0
            end
        end
    end
    local fd = now < s.fdUntil
    if fd and not s.fd then
        s.fastDirect, s.directOff, s.directUntil = false, nil, nil
        s.hitOff, s.hitBucket, s.fastHitAt = nil, nil, nil
    end

    local sig = Resolver.aaSig(s, dd, jitter, yaw, prev)
    if s.sig == nil then
        s.sig, s.sigAt, s.sigLock = sig, tickN, sig
    elseif sig ~= s.sig then
        s.sig = sig
        s.sigAt = tickN
    elseif s.sigLock ~= sig and tickN - s.sigAt >= 20 then
        s.sigLock = sig
        Resolver.onAAChange(s, now)
    end

    local hasDelta = dd >= 8 or dd <= -8
    if isTarget and math_abs(dd) >= 8 then s.ddSign = dd >= 0 and 1 or -1 end
    s.arms = nil
    if isTarget and Arms.on and tickN % 3 == (s.slot or 0) % 3 then
        local ok, axis = pcall(armsAxis, p)
        if ok then
            if axis ~= nil then
                s.arms = axis
                if speed < 2 and not inAir then armsFit(Arms.feet, axis, lby) end
            end
        else
            Arms.fails = Arms.fails + 1
            if Arms.fails >= 3 then Arms.on = false end
        end
    end

    if isTarget and s ~= nil then
        local h = s.yawHist
        if h == nil then
            h = {}
            s.yawHist = h
            s.yawN = 0
        end
        local c = (s.yawCount or 0) + 1
        s.yawCount = c
        local n = (c - 1) % 16 + 1
        s.yawN = math_min(c, 16)
        h[n] = wrap180(ref)
        local fh = s.feetHist
        if fh == nil then
            fh = {}
            s.feetHist = fh
        end
        fh[n] = wrap180(lby)
        if c >= 6 then
            local fmx, fmn = -9999, 9999
            for i = 1, 16 do
                local v = fh[i]
                if v ~= nil then
                    if v > fmx then fmx = v end
                    if v < fmn then fmn = v end
                end
            end
            s.lbySpread = fmx - fmn
        end
        if tickN % 2 == 0 then Resolver.staticRead(s, now) end
        Resolver.classify(s, now)
    end
    local prevAng = s.angPrev
    local prevAt = s.angPrevAt
    if prevAng ~= nil and prevAt ~= nil and now > prevAt + 0.004 then
        local d = (lby - prevAng + 180) % 360 - 180
        local inst = d / (now - prevAt)
        if inst > 900 then inst = 900 elseif inst < -900 then inst = -900 end
        s.rotRate = (s.rotRate or 0) * 0.7 + inst * 0.3
    end
    s.angPrev = lby
    s.angPrevAt = now
    do
        local gap = wrap180(yaw - lby)
        local sg = gap > 3 and 1 or (gap < -3 and -1 or 0)
        if sg ~= 0 then
            if s.lastGapSign ~= nil and sg ~= s.lastGapSign then
                if s.gapFlipAt ~= nil then
                    local interval = now - s.gapFlipAt
                    if interval > 0.03 and interval < 4 then
                        s.flipPeriod = (s.flipPeriod or interval) * 0.6 + interval * 0.4
                    end
                end
                s.gapFlipAt = now
                s.gapFlipN = (s.gapFlipN or 0) + 1
            end
            s.gapSign = sg
            s.lastGapSign = sg
        end
    end
    do
        local gap = wrap180(yaw - lby)
        s.eyeGap = gap
        local gh = s.gapHist
        if gh == nil then
            gh = {}
            s.gapHist = gh
            s.gapN = 0
        end
        local c = (s.gapCount or 0) + 1
        s.gapCount = c
        local n = (c - 1) % 16 + 1
        s.gapN = math_min(c, 16)
        gh[n] = gap
        local mag = math_abs(gap)
        local c2 = (s.gapAbsCount or 0) + 1
        s.gapAbsCount = c2
        s.gapAbsN = math_min(c2, 16)
        local nh = s.gapAbsHist
        if nh == nil then
            nh = {}
            s.gapAbsHist = nh
        end
        nh[(c2 - 1) % 16 + 1] = mag
        if s.gapAbsN >= 8 then
            local amx, amn = -9999, 9999
            for i = 1, 16 do
                local v = nh[i]
                if v ~= nil then
                    if v > amx then amx = v end
                    if v < amn then amn = v end
                end
            end
            s.magSpread = amx - amn
            s.magMedian = (amx + amn) * 0.5
            s.magMax = amx
        else
            s.magSpread = 999
            s.magMedian = 0
        end
        if s.gapN >= 6 then
            local mx, mn = -9999, 9999
            for i = 1, 16 do
                local v = gh[i]
                if v ~= nil then
                    if v > mx then mx = v end
                    if v < mn then mn = v end
                end
            end
            s.gapSpread = mx - mn
            s.gapStable = (mx - mn) < 26 and math_abs(gap) >= 8
        else
            s.gapSpread = 999
            s.gapStable = false
        end
    end
    if isTarget then
        if math_abs(s.eyeGap or 0) <= 92 then
            s.saneEye = yaw
            if s.defActive then
                s.defPre = yaw
                local pg = wrap180(yaw - lby)
                s.defSide = pg >= 0 and 1 or -1
            end
            if s.defActive and now >= (s.defUntil or 0) then s.defActive = false end
        else
            if not s.defActive then
                s.defPre = s.saneEye or yaw
                local pg = wrap180((s.defPre or 0) - lby)
                s.defSide = pg >= 0 and 1 or -1
            end
            s.defActive = true
            s.defUntil = now + 0.35
        end
        if (s.gapN or 0) >= 6 then
            local gh = s.gapHist
            local ps, pn, ns, nn = 0, 0, 0, 0
            for i = 1, 16 do
                local v = gh[i]
                if v ~= nil then
                    if v > 3 then
                        ps = ps + v
                        pn = pn + 1
                    elseif v < -3 then
                        ns = ns + v
                        nn = nn + 1
                    end
                end
            end
            if pn >= 2 and nn >= 2 then
                s.clusPos = ps / pn
                s.clusNeg = ns / nn
                s.clusAt = now + 0.25
            end
            local gq = math_floor((s.eyeGap or 0) / 5 + 0.5) * 5
            if s.cycLast == nil or math_abs(gq - s.cycLast) > 6 then
                local q = s.cycSeq
                if q == nil then
                    q = {}
                    s.cycSeq = q
                end
                s.cycN = (s.cycN or 0) + 1
                q[(s.cycN - 1) % 6 + 1] = gq
                s.cycLast = gq
            end
            local q = s.cycSeq
            if q ~= nil and (s.cycN or 0) >= 6 then
                local v1 = q[(s.cycN - 6) % 6 + 1]
                local v2 = q[(s.cycN - 5) % 6 + 1]
                local v3 = q[(s.cycN - 4) % 6 + 1]
                local v4 = q[(s.cycN - 3) % 6 + 1]
                local v5 = q[(s.cycN - 2) % 6 + 1]
                local v6 = q[(s.cycN - 1) % 6 + 1]
                if v1 == v4 and v2 == v5 and v3 == v6 and v1 ~= v2 and v2 ~= v3 and v1 ~= v3 then
                    s.cycPredAt = now + 0.1
                else
                    s.cycPredAt = nil
                end
            else
                s.cycPredAt = nil
            end
            local fp = s.flipPeriod
            if fp ~= nil and fp > 0.03 and fp < 1.0 and s.gapFlipAt ~= nil and (s.gapSign or 0) ~= 0 then
                local flips = math_floor((now - s.gapFlipAt) / fp)
                local sg = s.gapSign
                if flips % 2 == 1 then sg = -sg end
                s.jitPredSide = sg
                s.jitPredAt = now + 0.25
            else
                s.jitPredAt = nil
            end
        end
        if speed ~= nil and speed < 1.2 then
            if s.stillAt == nil then
                s.stillAt = now
                s.lbyNext = now + 0.22
            end
            if now > (s.lbyNext or 0) + 0.12 then
                s.lbyNext = (s.lbyNext or now) + 1.1
                if now > s.lbyNext + 0.12 then s.lbyNext = now + 1.1 end
            end
            s.lbyWin = now >= (s.lbyNext or 0)
        else
            s.stillAt = nil
            s.lbyWin = false
        end
    end
    -- Repeated crouch transitions are only a suspicion, not proof of fake duck.
    -- Keep a separate model so alternating pose does not contaminate STAND/DUCK.
    local bucket = fd and "FD" or (ctx == 4 and "AIR" or (ctx == 3 and "DUCK" or (ctx == 2 and "MOVE" or "STAND")))
    local legit = false
    if Resolver.legitOK == false and now >= (Resolver.legitHold or 0) then Resolver.legitOK = true end
    if Resolver.legitOK and not jitter and not hasDelta and dd < 5 and dd > -5 and now >= s.suspectUntil then
        local e = (lby - yaw + 180) % 360 - 180
        if e < 12 and e > -12 and (tw == nil or (tw < 5 and tw > -5)) then legit = true end
    end
    if Resolver.legitOK and not legit and now >= s.suspectUntil and not jitter and math_abs(dd) < 3 and math_abs((lby - yaw + 180) % 360 - 180) < 4 then
        legit = true
    end
    if Resolver.legitOK and now >= s.suspectUntil and (s.magMedian or 99) < 4 and s.gapN ~= nil and s.gapN >= 8 and not jitter then legit = true end

    if cfg.res_pitchdesync ~= true and s.pd ~= nil then
        -- A numeric Force pitch value turns Force pitch back on in this engine.
        if API3.resetpp ~= nil then
            pcall(API3.resetpp, p)
        elseif plist_set ~= nil then
            pcall(plist_set, p, "Force pitch value", nil)
            pcall(plist_set, p, "Force pitch", false)
        end
        s.pd = nil

    end

    if s.fastDirect and (jitter or fd or s.defActive or s.flick
        or s.directKey ~= bucket or now >= (s.directUntil or 0)) then
        s.fastDirect, s.directOff, s.directUntil = false, nil, nil
    end
    local hyp, ang = 0, yaw
    if legit then
        ang = wrap180(ref)
        s.nBucket, s.nKey = bucket, bucket
        s.lead = 0
    else
        hyp = 1
        local lead = 0
        if s.rotRate ~= nil and R.latency ~= nil then
            local sec = 0.031 + R.latency * 0.25
            local cap = (jitter or math_abs(s.rotRate) > 150) and 0 or 8
            if cap ~= 0 then
                lead = clamp(s.rotRate * sec, -cap, cap)
                if lead < 0.5 and lead > -0.5 then lead = 0 end
            end
            s.lead = lead
        end
        s.lead = lead
        if not fd and s.directOff ~= nil and s.directUntil ~= nil and now < s.directUntil
            and (s.directKey == nil or s.directKey == bucket) then
            ang = wrap180(lby + s.directOff + lead)
            s.nBucket, s.nKey = bucket, bucket
            s.nTag = "NEU:DIR"
        else
            local animOff, torsoOff = nil, nil
            if cfg.res_anim == true and isTarget and Resolver.animOK then
                local okA, anim = pcall(get_anim, p)
                if okA and type(anim) == "table" then
                    if type(anim.dual_feet_yaw) == "number" then animOff = wrap180(anim.dual_feet_yaw - lby) end
                    if type(anim.torso_yaw) == "number" then torsoOff = wrap180(anim.torso_yaw - lby) end
                    if animOff ~= nil then Resolver.animUsed = (Resolver.animUsed or 0) + 1 end
                end
            end
            if cfg.res_anim == true and animOff == nil and isTarget then
                Resolver.animLby = lby
                local okA, o = pcall(Resolver.animRead, p, now)
                if okA and o ~= nil and Resolver.animUsable(s, o, now) then
                    animOff = o
                    s.animOff = o
                    Resolver.animUsed = (Resolver.animUsed or 0) + 1
                end
            end
            if isTarget and traceLib ~= nil
                and tickN >= (s.wallAt or 0) then
                s.wallAt = tickN + 32
                local eye = nil
                if has(client, "eye_position") then
                    local okE, ep = pcall(client.eye_position)
                    if okE and ep ~= nil then eye = ep end
                end
                local head = nil
                if get_hitbox ~= nil then
                    local okH, hp2 = pcall(get_hitbox, p, "head")
                    if okH and hp2 ~= nil then head = hp2 end
                end
                if eye ~= nil and head ~= nil and isVec(eye) and isVec(head) then
                    local dx, dz = head.X - eye.X, head.Z - eye.Z
                    local len = math_sqrt(dx * dx + dz * dz)
                    if len > 1 then
                        local rx, rz = -dz / len * 1.6, dx / len * 1.6
                        local okL, fL = pcall(traceLib.line, eye, Vector3.new(head.X - rx, head.Y, head.Z - rz))
                        local okR, fR = pcall(traceLib.line, eye, Vector3.new(head.X + rx, head.Y, head.Z + rz))
                        if okL and okR and type(fL) == "number" and type(fR) == "number"
                            and math_abs(fL - fR) >= 0.12 then
                            s.wallSide = fL < fR and 1 or -1
                        end
                    end
                end
            end
            local rSide = 0
            if isTarget and Resolver.canRInfo then
                local okRI, ri = pcall(rage.get_resolver_info, p)
                if okRI and type(ri) == "table" then
                    local side = ri.side_number or ri.side
                    if type(side) == "number" then
                        rSide = side > 0 and 1 or (side < 0 and -1 or 0)
                    elseif type(side) == "string" then
                        side = string_lower(side)
                        if side == "left" then rSide = -1 elseif side == "right" then rSide = 1 end
                    end
                    if rSide ~= 0 then Resolver.rInfoUsed = (Resolver.rInfoUsed or 0) + 1 end
                end
            end
            local flipSide = 0
            if s.flipPeriod ~= nil and s.flipPeriod > 0.15 and s.flipPeriod < 1.2
                and s.gapFlipAt ~= nil and s.gapSign ~= nil and s.gapSign ~= 0 then
                local flips = math_floor((now - s.gapFlipAt) / s.flipPeriod)
                flipSide = (flips % 2 == 1) and -s.gapSign or s.gapSign
            end
            local peekSide = 0
            if isTarget and isVec(info.velocity) then
                local vel = info.velocity
                if type(vel.X) == "number" and type(vel.Z) == "number" then
                    local rad = math.rad(yaw)
                    local lat = vel.X * math_cos(rad) - vel.Z * math_sin(rad)
                    if lat > 2.2 then peekSide = 1 elseif lat < -2.2 then peekSide = -1 end
                end
            end
            local yawDelta = wrap180(yaw - (s.nPrevEye or yaw))
            s.nPrevEye = yaw
            local S = SIGS
            S.dd, S.tw = dd, tw
            S.animOff, S.torsoOff, S.yawDelta = animOff, torsoOff, yawDelta
            S.speed, S.inAir = speed, inAir
            S.defensive = s.defActive == true
            S.rSide, S.flipSide = rSide, flipSide
            S.jitter, S.peekSide = jitter, peekSide
            S.wallSide = s.wallSide
            S.maxGap = ((s.magSpread or 999) < 26) and s.magMax or nil
            S.lbyWin = s.lbyWin == true
            local off
            if cfg.res_mode == "Adaptive" then
                off = Resolver.altSolve(s, bucket, S)
            else
                off = Resolver.nSolve(s, bucket, S, tickN)
            end
            s.nBucket = bucket
            ang = wrap180(lby + off + lead)
        end
    end
    s.sampleAge = now - (s.sampleAt or now)
    s.sampleAt = now

    local pf, pv = false, 0
    if cfg.res_pitchdesync == true and not legit and hn >= 8 then
        local c1, c2, c3 = pbc[1], pbc[2], pbc[3]
        local mj, mc = 1, c1
        if c2 > mc then mj = 2; mc = c2 end
        if c3 > mc then mj = 3; mc = c3 end
        if mj ~= b and mc * 10 >= hn * 6 then
            pf = true
            if #s.pHist >= 6 and s.pMed == s.pMed then
                pv = s.pMed
            else
                pv = pbs[mj] / mc
            end
        end
    end

    if s.misses > 0 and now - s.lastMiss > 3 then
        s.misses = s.misses - 1
        s.lastMiss = now
    end
    local misses = s.misses
    if misses >= 2 then s.missLimit = true else s.missLimit = false end
    s.baimUntil = 0
    local baim = false
    local safe = false

    s.yaw = yaw
    s.lby = lby
    s.ref = ref
    s.pitch = pitch
    s.jitter = jitter
    s.legit = legit
    s.fd = fd
    s.flick = pf
    s.hyp = hyp
    s.ang = ang
    s.baim = baim
    s.safe = safe

    s.wantYaw = ang
    if isTarget and hyp ~= 0 then s.shotOff = wrap180(ang - ref) end
    if isTarget or s.aForce == true then
        applyOverrides(s, p, not legit, ang, pf, pv, baim, safe, now, isTarget)
    end
end

function Resolver.staticRead(s, now)
    local h = s.yawHist
    local n = s.yawN or 0
    if h == nil or n < 6 then return false end
    local mx, mn, mean = -9999, 9999, 0
    local c, anchor = 0, nil
    for i = 1, 16 do
        local v = h[i]
        if v ~= nil then
            if anchor == nil then anchor = v end
            v = anchor + wrap180(v - anchor)
            c = c + 1
            mean = mean + v
            if v > mx then mx = v end
            if v < mn then mn = v end
        end
    end
    if c < 6 then return false end
    mean = mean / c
    s.feetSpread = mx - mn
    s.feetMean = wrap180(mean)
    s.staticMask = (mx - mn) < 12 and math_abs(s.rotRate or 0) < 60
    s.maskNone = s.staticMask and math_abs(s.eyeGap or 999) < 6
    return s.staticMask
end

function Resolver.classify(s, now)
    if now >= (s.clsAt or 0) then
        s.clsAt = now + 0.25
        local h = s.yawHist
        local n = s.yawN or 0
        local cls = 0
        if n >= 8 then
            local mx, mn, sum, flips = -9999, 9999, 0, 0
            local prevSign = nil
            for i = 1, n do
                local v = h[i]
                if v ~= nil then
                    if v > mx then mx = v end
                    if v < mn then mn = v end
                    sum = sum + v
                    local d = v - (h[i - 1] or v)
                    local sg = d > 1 and 1 or (d < -1 and -1 or 0)
                    if sg ~= 0 then
                        if prevSign ~= nil and sg ~= prevSign then flips = flips + 1 end
                        prevSign = sg
                    end
                end
            end
            local spread = mx - mn
            if spread > 150 then cls = 3 end
            if flips >= 6 and spread > 40 then cls = 1 end
            if spread > 120 and flips < 4 then cls = 2 end
            if spread <= 20 then cls = 4 end
        end
        if cls ~= 0 then s.cls = cls end
    end
    return s.cls or 0
end

function Resolver.animRead(p, now)
    local R = Resolver
    if R.animBroken then return nil end
    if entity.get_anim_state == nil then R.animBroken = true return nil end
    if now < (R.animRetryAt or 0) then return nil end
    local ok, a = pcall(entity.get_anim_state, p)
    if not ok then
        R.animFails = (R.animFails or 0) + 1
        R.animRetryAt = now + 2
        return nil
    end
    if type(a) ~= "table" then return nil end
    local eye = a.eye_angles_y
    local feet = a.goal_feet_yaw
    if feet == nil then feet = a.goal_feet_yaw_goal end
    local des = a.desync
    local off = nil
    if type(feet) == "number" then
        off = wrap180(feet - (Resolver.animLby or 0))
    elseif type(des) == "number" then
        off = des
    end
    if type(off) ~= "number" then return nil end
    if math_abs(off) < 2 then
        -- In this game goal_feet_yaw is derived from the same LBY reference.
        -- Treat the redundant zero as unavailable, not as independent proof.
        R.animZero = (R.animZero or 0) + 1
        return nil
    else
        R.animZero = 0
    end
    off = off * (R.animSign or 1)
    if off > 86 then off = 86 elseif off < -86 then off = -86 end
    return off, a
end

function Resolver.animUsable(s, off, now)
    local R = Resolver
    if off == nil or s == nil then return false end
    if (s.cls == 2) or (s.cls == 3) then return false end
    if s.noAA == true then return false end
    if now < (R.animBan or 0) then return false end
    return true
end

function Resolver.verify(p, s, ang, now, force)
    local R = Resolver
    if plist_get == nil then return end
    if force ~= true then
        if now < (R.verifyAt or 0) then return end
        R.verifyAt = now + 0.12
    end
    local y = math_floor(ang * 0.5 + 0.5) * 2
    if s ~= nil and s.aForce ~= true then
        if Resolver.writePlist(p, K_FORCE, true) then s.aForce = true end
    end
    if s == nil or s.aYaw ~= y or force == true then
        if Resolver.writePlist(p, K_YAW, y) then
            if s ~= nil then s.aYaw = y end
            R.reassert = (R.reassert or 0) + 1
        end
    end
    if s == nil then
        Resolver.writePlist(p, K_OFF, 0)
    elseif s.aOff ~= true or now >= (s.offReAt or 0) then
        if Resolver.writePlist(p, K_OFF, 0) then
            s.aOff = true
            s.offReAt = now + 0.5
        end
    end
    if s ~= nil then Resolver.fastYawSet(s, p, y) end
    if API3.getprop ~= nil and s ~= nil and type(s.aYaw) == "number"
        and now >= (s.propNext or 0) then
        s.propNext = now + 0.5
        local ok, v = pcall(API3.getprop, p, "resolved_yaw")
        if ok and type(v) == "number" then
            s.propYaw = v
            if math_abs(((v - s.aYaw + 180) % 360) - 180) > 6 then
                R.propMismatch = (R.propMismatch or 0) + 1
            end
        end
    end
    local pwant = nil
    if s ~= nil and s.aPF == true and type(s.aPV) == "number" then
        pwant = s.aPV
    elseif s ~= nil and type(s.pd) == "number" then
        pwant = s.pd
    end
    if pwant ~= nil then
        local cur = nil
        if API3.getpp ~= nil then
            local ok, v = pcall(API3.getpp, p)
            if ok and type(v) == "number" then cur = v end
        end
        if cur == nil and API3.getprop ~= nil then
            local ok, v = pcall(API3.getprop, p, "resolved_pitch")
            if ok and type(v) == "number" then cur = v end
        end
        if cur == nil or math_abs(cur - pwant) > 1 then
            pcall(plist_set, p, K_PV, pwant)
            pcall(plist_set, p, K_PF, true)
            if API3.setpp ~= nil then pcall(API3.setpp, p, pwant) end
            if type(s.pd) == "number" then s.pdAt = now + 1.0 end
            R.pitchReassert = (R.pitchReassert or 0) + 1
        end
    end
end

function Resolver.restoreEngine()
    local R, saved = Resolver, Resolver.engSaved
    if saved == nil then return end
    local specs = {
        { "is_resolver_enabled", "set_resolver_enabled", "enabled", true },
        { "get_resolver_mode", "set_resolver_mode", "mode", "Adaptive" },
        { "get_resolver_miss_limit", "set_resolver_miss_limit", "limit", 2 },
        { "get_resolver_baim_after_misses", "set_resolver_baim_after_misses", "baim", 0 },
    }
    for i = 1, #specs do
        local spec = specs[i]
        if saved[spec[3]] ~= nil and has(rage, spec[1]) and has(rage, spec[2]) then
            local ok, current = pcall(rage[spec[1]])
            if ok and current == spec[4] then pcall(rage[spec[2]], saved[spec[3]]) end
        end
    end
    R.engSaved, R.engOn, R.engMode, R.engLim, R.engBaim = nil, nil, nil, nil, nil
end
function Resolver.syncEngine(on)
    local R = Resolver
    local wantOn = on == true and cfg.res == true
    if not wantOn then Resolver.restoreEngine() return end
    if R.engSaved == nil then
        local saved = {}
        for _, item in ipairs({
            { "is_resolver_enabled", "enabled" }, { "get_resolver_mode", "mode" },
            { "get_resolver_miss_limit", "limit" }, { "get_resolver_baim_after_misses", "baim" },
        }) do
            if has(rage, item[1]) then
                local ok, value = pcall(rage[item[1]])
                if ok then saved[item[2]] = value end
            end
        end
        R.engSaved = saved
    end
    if R.engOn ~= true and has(rage, "set_resolver_enabled") then
        if pcall(rage.set_resolver_enabled, true) then R.engOn = true end
    end
    if has(rage, "is_resolver_enabled") and (R.engWatchAt or 0) <= clock() then
        R.engWatchAt = clock() + 0.5
        local ok, enabled = pcall(rage.is_resolver_enabled)
        if ok and enabled ~= true and has(rage, "set_resolver_enabled") then
            if pcall(rage.set_resolver_enabled, true) then
                R.engTakeovers = (R.engTakeovers or 0) + 1
                if Contention ~= nil then Contention.takeovers = Contention.takeovers + 1 end
            end
        end
    end
    if R.engMode ~= "Adaptive" and has(rage, "set_resolver_mode") then
        if pcall(rage.set_resolver_mode, "Adaptive") then R.engMode = "Adaptive" end
    end
    if R.engLim ~= 2 and has(rage, "set_resolver_miss_limit") then
        if pcall(rage.set_resolver_miss_limit, 2) then R.engLim = 2 end
    end
    if R.engBaim ~= 0 and has(rage, "set_resolver_baim_after_misses") then
        if pcall(rage.set_resolver_baim_after_misses, 0) then R.engBaim = 0 end
    end
end

function Resolver.note(tag, text)
    local D = Resolver.log
    if D == nil then
        D = {}
        Resolver.log = D
        Resolver.logN = 0
        Resolver.logI = 0
    end
    local i = (Resolver.logI or 0) % 24 + 1
    Resolver.logI = i
    D[i] = string_format("%6.2f %s %s", clock() % 1000, tag, text)
    Resolver.logN = math_min((Resolver.logN or 0) + 1, 24)
    if cfg.log_res then log("[res] " .. tag .. " " .. text, 190, 200, 255) end
end

function Resolver.tick(now, tickN)
    local R = Resolver
    if tickN % 64 == 0 and has(client, "latency") then
        local ok, v = pcall(client.latency)
        if ok and type(v) == "number" and v >= 0 and v < 1 then R.latency = v end
    end
    R.tickN = tickN
    R.ticks = (R.ticks or 0) + 1
    local okTick, errTick = pcall(Resolver.tickBody, now, tickN)
    if not okTick then
        R.faults = (R.faults or 0) + 1
        R.lastFault = tostring(errTick)
        if R.faults <= 3 then report("resolver tick", errTick) end
        if R.faults > 12 then pcall(Resolver.releaseAll) end
    end
end

function Resolver.tickBody(now, tickN)
    local R = Resolver
    local sample = tickN % 8 == 0
    local t0 = sample and clock() or 0
    R.active = true
    R.now = now
    R.lastTick = tickN
    local doResolve = cfg.res == true
    if tickN % 32 == 0 and has(client, "latency") then
        local okL, lat = pcall(client.latency)
        if okL and type(lat) == "number" and lat == lat then
            R.leadTicks = clamp(math_floor(lat * 64 + 0.5) + 1, 1, 8)
        end
    end
    R.armed = doResolve or cfg.lethal == true or cfg.adapthc == true
    local lethalThr = Rage.lethalThr
    R.wepOn = cfg.thud == true
    R.vis = R.wepOn or cfg.kfx == true
    local live, liveN = R.live, 0

    local states = R.states
    local tgt = rage.get_target()
    local tkey, tslot = nil, nil
    if type(tgt) == "table" then
        local tp = tgt.player
        tslot = tgt.slot
        if tp ~= nil then
            tkey = keyOf(tp)
        elseif tslot ~= nil then
            local ts = R.bySlot[tslot]
            if ts ~= nil then tkey = ts.key end
        end
    end

    R.tickPhase = (R.tickPhase or 0) + 1
    local enemies = R.cache
    if enemies == nil or (R.cacheAt or -1) < 0 or tickN - R.cacheAt >= 16 then
        local okL, list = pcall(get_enemies)
        if okL and type(list) == "table" then
            enemies = list
            R.cache = list
            R.cacheAt = tickN
            Roster.n = #list
        else
            enemies = R.cache
        end
    end
    local stride = R.slow and R.stride or 1
    if tickN % 32 == 0 then R.slow = (R.cost or 0) > 0.0016 end
    local target = nil
    if not doResolve and R.ownP ~= nil then
        Resolver.dropOwnership()
        for _, st in pairs(states) do Resolver.fastYawRestore(st, st.player) end
    end
    if doResolve and R.ownP ~= nil and R.ownYaw ~= nil and R.ownLife ~= nil and tickN % 2 == 0 then
        local so = R.states[R.ownKey]
        if so ~= nil and so.life == R.ownLife and R.ownP == so.player
            and so.key == tkey and so.legit ~= true and so.aForce == true then
            pcall(Resolver.verify, R.ownP, so, R.ownYaw, now, true)
        else
            Resolver.dropOwnership()
        end
    end
    local heavy = (R.cost or 0) <= 0.0025
    local passBudget = heavy and 99 or 2
    if enemies == nil then passBudget = 0 end
    local fullUsed = 0
    if enemies ~= nil then
        for i = 1, #enemies do
            local p = enemies[i]
            local key = keyOf(p)
            if key ~= nil then
                local s = states[key]
                if s == nil then
                    s = newState(key, p, now)
                    states[key] = s
                end
                s.player = p
                s.seen = tickN
                local isTarget = key == tkey
                if isTarget then target = s end
                local full = isTarget or heavy
                if not full and tickN - (s.seenFull or -999) >= 16 then
                    full = true
                    s.seenFull = tickN
                end
                if not full and (i % 3 == (tickN % 3)) then
                    if fullUsed < passBudget then
                        full = true
                        fullUsed = fullUsed + 1
                    else
                        s.deferN = (s.deferN or 0) + 1
                    end
                end
                local skip = not heavy and not isTarget and (tickN + i) % 3 ~= 0
                if not skip then
                    local okE, errE = pcall(updateEnemy, s, p, now, tickN, isTarget, full, doResolve, lethalThr)
                    if not okE then
                        R.enemyFaults = (R.enemyFaults or 0) + 1
                        R.lastEnemyFault = tostring(errE)
                    end
                end
                if isTarget then R.targetFresh = tickN end
                if s.alive then
                    liveN = liveN + 1
                    live[liveN] = s
                end
            end
        end
    end
    if cfg.dorm == true and enemies ~= nil then
        local hold = cfg.dorm_hold
        if type(hold) ~= "number" then hold = 4 end
        for _, s in pairs(states) do
            if s.alive and not s.dormant and now - (s.freshAt or -1000) > 0.25
                and now - (s.freshAt or -1000) <= hold and s.player ~= nil then
                s.dormant = true
                R.dormantN = (R.dormantN or 0) + 1
            end
            if s.dormant then
                if now - (s.freshAt or -1000) > hold or (s.hp or 100) <= 0 then
                    s.dormant = false
                    if s.dormPrio then
                        s.dormPrio = false
                        if s.player ~= nil and plist_set ~= nil then pcall(plist_set, s.player, "High priority", false) end
                    end
                else
                    if not s.dormPrio and now - (s.freshAt or -1000) <= 1.5 then
                        s.dormPrio = true
                        if plist_set ~= nil then pcall(plist_set, s.player, "High priority", true) end
                    end
                    if s.aForce == true and type(s.ang) == "number" then
                        pcall(Resolver.verify, s.player, s, s.ang, now)
                    end
                    liveN = liveN + 1
                    live[liveN] = s
                end
            end
        end
    end
    for i = liveN + 1, R.liveN do live[i] = nil end
    R.liveN = liveN
    R.target = target
    if target ~= nil and type(tslot) == "number" and target.slot == nil then
        target.slot = tslot
        R.bySlot[tslot] = target
    end

    if tickN % 64 == 0 then
        for key, s in pairs(states) do
            if tickN - s.seen > 64 or tickN < s.seen then
                release(s)
                states[key] = nil
                if s.name ~= nil and R.byName[s.name] == s then R.byName[s.name] = nil end
                if s.slot ~= nil and R.bySlot[s.slot] == s then R.bySlot[s.slot] = nil end
            end
        end
    end

    if sample then
        local cost = clock() - t0
        cost = R.cost + (cost - R.cost) * 0.25
        R.cost = cost
        if tickN % 32 == 0 then
            R.stride = cost < 0.0008 and 1 or (cost < 0.0016 and 2 or (cost < 0.003 and 3 or 4))
        end
    end
end

function Resolver.dropOwnership()
    local R = Resolver
    R.ownP, R.ownKey, R.ownYaw, R.ownLife = nil, nil, nil, nil
end

function Resolver.releaseAll()
    if Resolver.dropOwnership ~= nil then Resolver.dropOwnership() end
    local R = Resolver
    R.active = false
    R.target = nil
    for i = 1, R.liveN do R.live[i] = nil end
    R.liveN = 0
    for _, s in pairs(R.states) do release(s) end
end

-- The engine uses a global hitbox override. Do not infer a per-target
-- guarantee when several players can be selected in the same engine pass.
Resolver.boxPolicy = { owned = false, saved = nil, last = nil }
function Resolver.sameBoxes(a, b)
    if type(a) ~= "table" or type(b) ~= "table" or #a ~= #b then return false end
    local seen = {}
    for i = 1, #a do seen[a[i]] = (seen[a[i]] or 0) + 1 end
    for i = 1, #b do
        local n = seen[b[i]] or 0
        if n < 1 then return false end
        seen[b[i]] = n - 1
    end
    return true
end
function Resolver.releaseBoxes()
    local B = Resolver.boxPolicy
    if not B.owned then return end
    if has(rage, "get_hitboxes") and has(rage, "override_hitboxes") then
        local ok, current = pcall(rage.get_hitboxes)
        if ok and Resolver.sameBoxes(current, B.last) then
            pcall(rage.override_hitboxes, B.saved)
        end
    end
    B.owned, B.saved, B.last = false, nil, nil
end
function Resolver.updateBoxes(enabled)
    local B = Resolver.boxPolicy
    if not enabled then
        B.nextCheck = 0
        Resolver.releaseBoxes()
        return
    end
    if not (has(rage, "get_hitboxes") and has(rage, "override_hitboxes")) then return end
    -- This used to run on every tick: one get_hitboxes round trip plus, with a
    -- live target, an eye_position read and two get_damage evaluations. The
    -- decision cannot change faster than the hitbox state does, so it is polled
    -- on a short timer instead of 64 times per second.
    local R = Resolver
    local nowTick = R.lastTick or 0
    if nowTick < (B.nextCheck or 0) then return end
    B.nextCheck = nowTick + 8
    local okCurrent, current = pcall(rage.get_hitboxes)
    if not okCurrent then return end
    if not B.owned then
        B.saved = current
        B.owned = true
    end
    -- Reuse this tick's resolver roster instead of rebuilding expensive
    -- entity.get_info snapshots for every opponent a second time.
    local wanted = B.want
    if wanted == nil then
        wanted = {}
        B.want = wanted
    end
    wanted[1], wanted[2] = "head", nil
    local target = R.target
    if target == nil and R.liveN == 1 then target = R.live[1] end
    if target ~= nil and target.alive == true and target.player ~= nil
        and target.seen == R.lastTick and has(rage, "get_damage") and has(client, "eye_position") then
        local okEye, eye = pcall(client.eye_position)
        if okEye and isVec(eye) then
            local okH, headDamage = pcall(rage.get_damage, eye, target.player, "head")
            if okH and type(headDamage) == "number" and headDamage == headDamage and headDamage <= 0 then
                local okC, chestDamage = pcall(rage.get_damage, eye, target.player, "chest")
                if okC and type(chestDamage) == "number" and chestDamage == chestDamage and chestDamage > 0 then
                    -- A single target permits chest-only; with many targets,
                    -- keep head enabled because this override affects them all.
                    if R.liveN == 1 then
                        wanted[1], wanted[2] = "chest", nil
                    else
                        wanted[1], wanted[2] = "head", "chest"
                    end
                end
            end
        end
    end
    if not Resolver.sameBoxes(current, wanted) then
        local ok = pcall(rage.override_hitboxes, wanted)
        if not ok then return end
    end
    B.last = wanted
end

function Resolver.result(rec, hit, head, resolverMiss, now)
    local R = Resolver
    local s = rec.s
    if s == nil or s.life ~= rec.life or R.states[s.key] ~= s then return end
    if rec.fd and not hit and resolverMiss then
        -- Duck rollback may change vertical hitbox position independently of yaw.
        R.misses = R.misses + 1
        R.fdUncertain = (R.fdUncertain or 0) + 1
        R.dirty = true
        return
    end
    if rec.hyp == 0 then
        if not rec.legit then return end
        if resolverMiss then
            -- A server-labelled resolver miss is evidence against the initial
            -- no-AA hypothesis, not proof that the next chosen angle will hit.
            if type(rec.ang) == "number" and type(rec.lby) == "number" then
                local bucket = rec.nBucket or s.nKey or s.nBucket or "STAND"
                local off = wrap180(rec.ang - rec.lby - (rec.lead or 0))
                if rec.mode == "Adaptive" then Resolver.altTeach(s, bucket, off, false, 0)
                else Resolver.nTeach(s, bucket, off, false, 0) end
            end
            s.legitMiss = s.legitMiss + 1
            local hold = 10 * s.legitMiss
            if hold > 120 then hold = 120 end
            s.suspectUntil = now + hold
            s.misses = s.misses + 1
            s.streak = s.streak + 1
            s.lastMiss = now
            R.misses = R.misses + 1
            R.legitMiss = R.legitMiss + 1
            if R.legitMiss >= 6 and R.legitMiss > R.legitHit then
                R.legitOK = false
                R.legitHold = now + 6
            end
            R.dirty = true
        elseif hit and head then
            R.hits = R.hits + 1
            R.legitHit = R.legitHit + 1
            R.dirty = true
        end
        return
    end
    local bucket = rec.nBucket or s.nKey or s.nBucket or "STAND"
    -- Teach the underlying hypothesis, not the temporary motion lead.
    local usedOff = wrap180(rec.ang - rec.lby - (rec.lead or 0))
    if hit then
        local w = 0
        if head then w = 1 elseif isBody(rec.hitbox) then w = 0.4 end
        if w > 0 then
            if rec.mode == "Adaptive" then Resolver.altTeach(s, bucket, usedOff, true, w)
            else Resolver.nTeach(s, bucket, usedOff, true, w) end
        end
        if head then
            R.hits = R.hits + 1
            Resolver.nHits = Resolver.nHits + 1
            local cleanOff = usedOff
            if not rec.fd and not s.fd and not s.jitter and not s.defActive and not s.flick
                and s.hitOff ~= nil and math_abs(wrap180(cleanOff - s.hitOff)) <= 12
                and s.hitBucket == bucket and now >= (s.fastHitAt or now)
                and now - (s.fastHitAt or -1000) <= 1.5 then
                s.directOff = cleanOff
                s.directKey = bucket
                s.directUntil = now + (cfg.fast_res == true and 1.25 or 2.5)
                s.fastDirect = true
            end
            if rec.fd or s.fd then
                s.hitOff, s.hitBucket, s.fastHitAt = nil, nil, nil
            else
                s.hitOff, s.hitBucket, s.fastHitAt = cleanOff, bucket, now
            end
            s.misses = 0
            s.streak = 0
            s.ctxMiss[rec.ctx] = 0
            if rec.arms ~= nil then armsFit(Arms.truth, rec.arms, rec.ang) end
            R.dirty = true
        end
        return
    end
    if not resolverMiss then return end
    if s.directOff ~= nil and math_abs(wrap180(usedOff - s.directOff)) <= 12 then
        s.directOff = nil
        s.directUntil = nil
        s.hitOff = nil
        s.fastDirect = false
    end
    R.misses = R.misses + 1
    s.misses = s.misses + 1
    s.streak = s.streak + 1
    s.lastMiss = now
    s.rev[rec.ctx] = (s.rev[rec.ctx] or 0) + 1
    if rec.mode == "Adaptive" then Resolver.altTeach(s, bucket, usedOff, false, 0)
    else Resolver.nTeach(s, bucket, usedOff, false, 0) end
    R.dirty = true
end

Guard.enforce = function(reason)
    if Guard.tripped then return end
    Guard.tripped = true
    Guard.reason = tostring(reason or "guard")
    for _, st in pairs(Resolver.states) do
        st.nMem = nil
        st.altMem = nil
        st.directOff = nil
        st.directUntil = nil
    end
    for i = 1, NB_N do Resolver.nGlobal[i] = 0 end
end

function Resolver.resetMemory()
    local R = Resolver
    if Resolver.flushDT ~= nil then Resolver.flushDT() end
    for _, s in pairs(R.states) do
        if s.nMem ~= nil then
            for _, m in pairs(s.nMem) do
                for i = 1, NB_N do m.logP[i] = m.logP[i] * 0.65 end
                m.stayCnt = 1.5 + (m.stayCnt - 1.5) * 0.6
                m.flipCnt = 1.0 + (m.flipCnt - 1.0) * 0.6
                m.cacheTick = -1000
                m.ban = {}
                m.triedAt = {}
                m.strk = 0
            end
        end
        if s.altMem ~= nil then
            for _, m in pairs(s.altMem) do
                m.conf = (m.conf or 0) * 0.6
                m.tried = {}
            end
        end
        s.misses = 0
        s.streak = 0
        s.pin = 0
        s.pinUntil = 0
        s.baimUntil = 0
        s.suspectUntil = 0
        s.legitMiss = 0
        s.directOff = nil
        s.directUntil = nil
        s.hitOff = nil
        s.hitHyp = nil
        s.fastDirect = false
        s.nLockIdx, s.nLockKey = nil, nil
        s.bfPos, s.bfDirty, s.bfN = 1, -1, -1
    end
    R.hits = 0
    R.misses = 0
    R.legitOK = true
    R.legitHit = 0
    R.legitMiss = 0
    Arms.ok = false
    for k = 1, 2 do
        local a, b = Arms.truth[k], Arms.feet[k]
        a[1] = 0
        a[2] = 0
        a[3] = 0
        b[1] = 0
        b[2] = 0
        b[3] = 0
    end
    Arms.truth.n = 0
    Arms.feet.n = 0
end

function Resolver.describe(s)
    if s.hyp == 0 then return "OFF", 0 end
    local off = math_floor(wrap180(s.ang - s.lby) + 0.5)
    local level = 0
    if s.misses > 0 then level = 2 end
    return (s.nTag or "NEU") .. " " .. (off >= 0 and "+" or "") .. off .. "\194\176", level
end

function Resolver.printStats()
    local R = Resolver
    if R.hits + R.misses == 0 then return end
    log("resolver: " .. R.hits .. " head hits, " .. R.misses .. " resolver misses this session")
    local bestI, bestV = 9, -1e9
    for i = 1, NB_N do
        if (R.nGlobal[i] or 0) > bestV then bestV, bestI = R.nGlobal[i], i end
    end
    log("neural session prior peaks at " .. tostring(NB_BINS[bestI]) .. " degrees ("
        .. math_floor(bestV * 100 + 0.5) / 100 .. ")")
end

function Resolver.loadStats()
    local data = dbRead(DB_RESOLVER)
    if type(data) ~= "table" or type(data.n) ~= "table" then return end
    for i = 1, NB_N do
        local v = tonumber(data.n[i] or data.n[tostring(i)])
        if v ~= nil and v == v and v > -30 and v < 30 then Resolver.nGlobal[i] = v * 0.6 end
    end
    local lh, lm = tonumber(data.legitHit), tonumber(data.legitMiss)
    if lh ~= nil and lm ~= nil then
        Resolver.legitHit = lh * 0.6
        Resolver.legitMiss = lm * 0.6
        if Resolver.legitMiss >= 6 and Resolver.legitMiss > Resolver.legitHit then Resolver.legitOK = false end
    end
end

function Resolver.saveStats()
    local R = Resolver
    R.dirty = false
    local n = {}
    for i = 1, NB_N do n[i] = math_floor((R.nGlobal[i] or 0) * 100 + 0.5) / 100 end
    dbWrite(DB_RESOLVER, { v = 2, n = n, legitHit = R.legitHit, legitMiss = R.legitMiss })
end

isHead = function(hitbox)
    if type(hitbox) == "string" then
        return string_find(string_lower(hitbox), "head", 1, true) ~= nil
    end
    return hitbox == 1
end

isBody = function(hitbox)
    if type(hitbox) == "string" then
        local h = string_lower(hitbox)
        return string_find(h, "chest", 1, true) ~= nil or string_find(h, "pelvis", 1, true) ~= nil
            or string_find(h, "torso", 1, true) ~= nil or string_find(h, "stomach", 1, true) ~= nil
            or string_find(h, "body", 1, true) ~= nil
    end
    return hitbox == 2 or hitbox == 3
end

for i = 1, 32 do
    Shots.pool[i] = {
        used = false, id = nil, t = 0, s = nil, life = 0, hyp = 0, ctx = 1, rev = 0,
        ang = 0, lby = 0, ref = 0, head = false, legit = false, retry = false, name = "?", hitbox = nil, point = nil, text = nil,
        vpos = nil, arms = nil, nBucket = nil, mode = "Default",
    }
end

function Shots.fire(id, s, name, hitbox, point, now)
    if id == 0 or id == "0" then id = nil end
    local S = Shots
    local c = S.cursor % S.size + 1
    S.cursor = c
    local rec = S.pool[c]
    if rec.id ~= nil and S.byId[rec.id] == rec then S.byId[rec.id] = nil end
    -- The game reports the last shot ID per target, not necessarily the
    -- shot that produced this result. Do not train on overlapping shots.
    local ambiguous = false
    if s ~= nil then
        for i = 1, S.size do
            local pending = S.pool[i]
            if pending ~= rec and pending.used and pending.s == s and now - pending.t <= 5 then
                pending.ambiguous = true
                ambiguous = true
            end
        end
    end
    rec.used = true
    rec.ambiguous = ambiguous
    rec.id = id
    rec.t = now
    rec.s = s
    rec.name = name
    rec.hitbox = hitbox
    rec.point = point
    rec.head = isHead(hitbox)
    rec.text = nil
    rec.vpos = nil
    rec.arms = nil
    rec.fd = false
    if s ~= nil then rec.vpos = s.pos end
    if id ~= nil then
        S.byId[id] = rec
        S.ids = true
    end
    if s ~= nil and Resolver.active and cfg.res then
        rec.life = s.life
        rec.legit = s.legit
        rec.hyp = s.hyp
        rec.ctx = s.ctx
        rec.rev = s.rev[s.ctx]
        rec.ang = s.aForce and type(s.aYaw) == "number" and s.aYaw or s.ang
        rec.lby = s.lby
        rec.ref = s.ref
        rec.retry = s.hyp ~= 0 and s.pin == s.hyp and now < s.pinUntil
        rec.arms = s.arms
        if s.hyp == 0 then
            rec.ang = s.yaw
            local ok, tgt = pcall(rage.get_target)
            if ok and type(tgt) == "table" then
                local yaw = tgt.resolved_yaw_deg
                if type(yaw) == "number" and yaw - yaw == 0 and tgt.player ~= nil and keyOf(tgt.player) == s.key then
                    rec.ang = wrap180(yaw)
                end
            end
        end
        rec.nBucket = s.nKey or s.nBucket
        rec.fd = s.fd == true
        rec.mode = cfg.res_mode
        rec.lead = (s.lead or 0) + (s.writeLead or 0)
        if s.hyp ~= 0 then rec.text = Resolver.describe(s) end
        return rec
    else
        rec.hyp = 0
        rec.life = -1
        rec.retry = false
    end
    return rec
end

function Shots.take(id, s, now)
    if id == 0 or id == "0" then id = nil end
    local S = Shots
    local rec = nil
    if id ~= nil then rec = S.byId[id] end
    if rec == nil and not (id ~= nil and id ~= 0 and S.ids) then
        local pool = S.pool
        local oldest = nil
        for i = 1, S.size do
            local r = pool[i]
            if r.used and now - r.t <= 2 and (s == nil or r.s == nil or r.s == s) then
                if oldest == nil or r.t < oldest.t then oldest = r end
            end
        end
        rec = oldest
    end
    if rec == nil or not rec.used then return nil end
    if s ~= nil and rec.s ~= nil and rec.s ~= s then return nil end
    rec.used = false
    if rec.id ~= nil and S.byId[rec.id] == rec then S.byId[rec.id] = nil end
    if now - rec.t > 5 then return nil end
    return rec
end

local REASONS = { resolver = true, spread = true, occlusion = true, death = true, lagcomp = true, unknown = true, ["?"] = true }
local function isReasonText(v)
    if type(v) ~= "string" then return false end
    local r = string_lower(v)
    if REASONS[r] then return true end
    local prefix = string.match(r, "^([%a]+)%s*[%[(]")
    return prefix ~= nil and REASONS[prefix] == true
end

local function field(t, k) return t[k] end
get = function(t, k)
    local ok, v = pcall(field, t, k)
    if ok then return v end
    return nil
end

readEvent = function(a, b, c, d)
    Config.EV.target = nil
    Config.EV.id = nil
    Config.EV.hitbox = nil
    Config.EV.damage = nil
    Config.EV.reason = nil
    Config.EV.hp = nil
    Config.EV.point = nil
    Config.EV.resolved_yaw = nil
    if type(a) == "table" then
        local target, id, hitbox, reason = get(a, "target"), get(a, "id"), get(a, "hitbox"), get(a, "reason")
        if target ~= nil or id ~= nil or hitbox ~= nil or reason ~= nil then
            Config.EV.target = target
            Config.EV.hitbox = hitbox
            Config.EV.reason = reason
            Config.EV.damage = get(a, "damage")
            Config.EV.hp = get(a, "health_remaining")
            Config.EV.point = get(a, "point")
            Config.EV.resolved_yaw = get(a, "resolved_yaw")
            if type(id) == "string" then id = tonumber(id) or id end
            if type(id) == "number" or type(id) == "string" then Config.EV.id = id end
            return
        end
    end
    Config.EV.target = a
    if type(b) == "string" then
        if isReasonText(b) then Config.EV.reason = b else Config.EV.hitbox = b end
    elseif type(b) == "number" then
        Config.EV.hitbox = b
    end
    if type(c) == "number" then Config.EV.damage = c end
    if type(d) == "string" then
        Config.EV.reason = d
    elseif type(c) == "string" then
        Config.EV.reason = c
    end
end

targetName = function(target, s, rec)
    if s ~= nil and s.name ~= nil then return s.name end
    if rec ~= nil and rec.name ~= nil and rec.name ~= "?" then return rec.name end
    if type(target) == "string" then return target end
    if target ~= nil and type(target) ~= "number" then
        local ok, n = pcall(readName, target)
        if ok and type(n) == "string" then return n end
    end
    if target ~= nil then
        local ok, info = pcall(get_info, target)
        if ok and type(info) == "table" and type(info.name) == "string" then return info.name end
    end
    return "?"
end
end

local AA = {
    ok = has(aa, "override_pitch") and has(aa, "override_yaw") and has(aa, "override_yaw_offset")
        and has(aa, "override_yaw_modifier") and has(aa, "override_body_yaw")
        and has(aa, "override_desync_limits") and has(aa, "override_inverter"),
    canChoke = has(aa, "is_fake_lag_choking"),
    canLag = has(aa, "override_fake_lag") and has(aa, "override_fake_lag_limit"),
    canVar = has(aa, "override_fake_lag_variability"),
    owned = false, lagOwned = false, since = 0, checked = false,
    st = 1, cand = 1, candN = 0,
    pkt = 0, skit = 0, walk = 0, stepVal = 0, stepUntil = 0,
    side = false, magL = 58, magR = 58, reroll = true, poison = false,
    variant = 1, hp = nil, panicUntil = 0, panicMode = 2,
    flFlip = false, flPrev = false, lag = 0,
    manual = 0, mready = false, kl = false, kr = false,
}
local Sound = { on = false, name = nil, kon = false, kname = nil }
do
local function weaponA() return client.get_weapon() end
local function weaponB() return weapon.get_active() end

local function localWeapon()
    if has(client, "get_weapon") then
        local ok, w = pcall(weaponA)
        if ok and type(w) == "table" then return w end
    end
    if has(weapon, "get_active") then
        local ok, w = pcall(weaponB)
        if ok and type(w) == "table" then return w end
    end
    return nil
end

Rage.canHc = has(rage, "override_hitchance")
Rage.canBase = has(rage, "get_hitchance")
Rage.canMd = has(rage, "override_min_damage") and has(rage, "get_min_damage")
Rage.canFB = has(rage, "override_force_baim")
Rage.canFS = has(rage, "override_force_safe_point")
Rage.canScope = has(weapon, "is_scoped")

local OPTICS = { "sniper", "ssg", "awp", "scout", "scar", "g3sg" }
local function readWeapon()
    local R = Rage
    local name, optic, scoped = "", false, false
    local w = localWeapon()
    if w ~= nil then
        if type(w.name) == "string" then name = string_lower(w.name) end
        local text = name
        if type(w.type) == "string" then text = text .. " " .. string_lower(w.type) end
        for i = 1, #OPTICS do
            if string_find(text, OPTICS[i], 1, true) ~= nil then
                optic = true
                break
            end
        end
        scoped = w.is_scoped == true or (type(w.scope_level) == "number" and w.scope_level > 0)
    end
    R.wepName = name
    R.optic = optic
    if not R.canScope then R.noscope = optic and not scoped end
end

local useMove = has(movement, "is_grounded") and has(movement, "is_ducking")
function Rage.motion()
    local grounded, duck, speed
    if useMove then
        grounded = movement.is_grounded()
        duck = movement.is_ducking()
        if has(movement, "get_speed") then speed = movement.get_speed() end
    end
    if type(grounded) ~= "boolean" or type(speed) ~= "number" then
        local info = get_info(Me.h)
        if type(info) == "table" then
            if type(grounded) ~= "boolean" then grounded = info.is_in_air ~= true end
            if type(duck) ~= "boolean" then duck = info.is_crouching end
            if type(speed) ~= "number" then speed = info.speed end
        end
    end
    if type(speed) ~= "number" then
        if PHSpeedOf ~= nil then speed = PHSpeedOf(0.2) end
    end
    if type(speed) ~= "number" and has(movement, "get_state") then
        local okS, st = pcall(movement.get_state)
        if okS and type(st) == "string" then
            if st == "InAir" then grounded = false elseif grounded == nil then grounded = true end
            if st == "Running" then speed = 16 end
        end
    end
    if type(speed) ~= "number" then speed = 0 end
    State.grounded = grounded ~= false
    State.duck = duck == true
    State.speed = speed
end

function Rage.ground()
    local grounded
    if useMove then grounded = movement.is_grounded() end
    if type(grounded) ~= "boolean" then
        local info = get_info(Me.h)
        if type(info) == "table" then grounded = info.is_in_air ~= true end
    end
    State.grounded = grounded ~= false
end

local function hasTarget()
    if Resolver.target ~= nil then return true end
    local ok, t = pcall(rage.get_target)
    return ok and t ~= nil
end

local function tickDamage(R, tickN)
    local force = nil
    if Rage.aiPeekState ~= nil and Rage.aiPeekState.dmgForce ~= nil then
        force = Rage.aiPeekState.dmgForce
    elseif R.peek then
        force = cfg.peek_dmg
    elseif cfg.dmg and Bind.dmg_key then
        force = cfg.dmg_val
    end
    if force ~= R.force then
        R.force = force
        R.resample = true
    end
    if force ~= nil then
        local want = force
        if cfg.lethal then
            local ts = Resolver.target
            if ts ~= nil and ts.alive then
                local hp = ts.hp
                if hp > 0 and hp < want then want = math_ceil(hp) end
            end
        end
        if want ~= R.md or tickN % 32 == 0 then
            rage.override_min_damage(want)
            R.md = want
            R.mdTick = tickN
        end
        return
    end
    if not cfg.lethal then
        if R.md ~= nil then
            rage.override_min_damage(nil)
            R.md = nil
        end
        return
    end
    if R.md == nil then
        if R.resample or R.baseMd == nil or tickN % 8 == 0 then
            R.resample = false
            local v = rage.get_min_damage()
            if type(v) == "number" then R.baseMd = v end
        end
    elseif tickN - R.mdTick >= 48 or tickN < R.mdTick then
        rage.override_min_damage(nil)
        R.md = nil
        R.resample = true
        return
    end
    local want = nil
    local ts = Resolver.target
    local base = R.baseMd
    if ts ~= nil and ts.alive and base ~= nil then
        local hp = ts.hp
        if hp > 0 and hp < base then want = math_ceil(hp) end
    end
    if want ~= R.md then
        if R.md == nil then R.mdTick = tickN end
        rage.override_min_damage(want)
        R.md = want
    end
end

function Rage.tick(now, tickN)
    local R = Rage

    if cfg.lethal or cfg.nshc or cfg.xhair then
        if now >= R.wepAt then
            R.wepAt = now + 0.25
            readWeapon()
            local thr = 0
            if cfg.lethal then
                local name = R.wepName
                local avg, n = R.bodyDmg[name], R.bodyN[name]
                local engineDmg = nil
                if has(rage, "get_damage") and Resolver.target ~= nil and Resolver.target.player ~= nil then
                    local from = nil
                    if has(client, "eye_position") then
                        local okE, ep = pcall(client.eye_position)
                        if okE and ep ~= nil then from = ep end
                    end
                    if from == nil then
                        local okR, rp = pcall(rootPosition)
                        if okR and rp ~= nil then from = rp end
                    end
                    if from ~= nil then
                        local okD, dmg = pcall(rage.get_damage, from, Resolver.target.player, "chest")
                        if okD and type(dmg) == "number" and dmg > 0 then engineDmg = dmg end
                    end
                end
                if engineDmg ~= nil then
                    thr = engineDmg * 0.85
                elseif avg ~= nil and n >= 2 then
                    thr = avg * 0.85
                else
                    local pd = Rage.predictDamage(name, 2, Rage.targetDist(), false)
                    if pd ~= nil then thr = pd * 0.85 end
                end
            end
            R.lethalThr = thr
        end
        if not cfg.lethal then R.lethalThr = 0 end
    else
        R.lethalThr = 0
        R.optic = false
    end

    R.peek = cfg.peek == true and BindFallback.read("peek_key") and hasTarget()
    if Rage.aiPeekTick ~= nil then
        local okPk, errPk = pcall(Rage.aiPeekTick)
        if not okPk then
            Rage.aiPeekErr = tostring(errPk)
            if Rage.aiPeekStop ~= nil then pcall(Rage.aiPeekStop) end
        end
    end

    if R.canHc then
        local want = nil
        local ts = Resolver.target
        if R.peek then
            want = cfg.peek_hc
        elseif cfg.airhc and not State.grounded then
            want = cfg.airhc_val
        elseif cfg.nshc and R.optic then
            if R.canScope and tickN % 4 == 0 then
                local ok, scoped = pcall(weapon.is_scoped)
                if ok then R.noscope = scoped ~= true else R.canScope = false end
            end
            if R.noscope then want = cfg.nshc_val end
        end
        if want == nil and ts ~= nil and ts.alive then
            if cfg.crouch and ts.crouch then
                want = cfg.crouch_val
            elseif cfg.adapthc and ts.hcBonus > 0 and R.baseHc ~= nil then
                want = R.baseHc + ts.hcBonus
                if want > 100 then want = 100 end
            end
        end
        if want == nil and R.hc == nil and cfg.adapthc and R.canBase and tickN % 16 == 0 then
            local noSpread = false
            if has(client, "get_server_info") then
                local okS, srv = pcall(client.get_server_info)
                if okS and type(srv) == "table" and srv.nospread == true then noSpread = true end
            end
            if noSpread then
                R.baseHc = 100
            else
                local ok, v = false, nil
                if ts ~= nil and ts.player ~= nil then ok, v = pcall(rage.get_hitchance, ts.player, "head") end
                if not ok or type(v) ~= "number" then ok, v = pcall(rage.get_hitchance) end
                if ok and type(v) == "number" then R.baseHc = v end
            end
        end
        if want ~= nil and cfg.spread_guard ~= false and want < 60 then want = 60 end
        if want ~= R.hc or (want ~= nil and tickN % 16 == 0) then
            rage.override_hitchance(want)
            R.hc = want
        end
    end

    if R.canMd then tickDamage(R, tickN) end

    if R.canFB then
        local want = BindFallback.read("fbaim")
        -- A global force-body bind conflicts with the resolver's head-first policy.
        if cfg.res == true then want = false end
        if want ~= R.fb then
            if pcall(rage.override_force_baim, want) then R.fb = want else R.canFB = false end
        end
    end
    if R.canFS then
        local want = BindFallback.read("fsafe")
        if want ~= R.fs then
            if pcall(rage.override_force_safe_point, want) then R.fs = want else R.canFS = false end
        end
    end
end

Rage.WEPS = {
    ["knife"] = { dmg = 25, rm = 0.99, ar = 1.7, mult = { 1.2, 1, 1, 1, 1, 1, 1 } },
    ["desert eagle"] = { dmg = 53, rm = 0.85, ar = 1.864, mult = { 3.9, 1, 1.25, 1, 1, 0.75, 0.75 } },
    ["ssg 08"] = { dmg = 88, rm = 0.98, ar = 1.7, mult = { 4, 1, 1.25, 1, 1, 0.75, 0.75 } },
    ["he grenade"] = { dmg = 98, rm = 1, ar = 1, mult = { 1, 1, 1, 1, 1, 1, 1 } },
    ["molotov"] = { dmg = 40, rm = 1, ar = 1, mult = { 1, 1, 1, 1, 1, 1, 1 } },
    ["zeus x27"] = { dmg = 500, rm = 0.95, ar = 2, mult = { 1, 1, 1, 1, 1, 1, 1 } },
}
function Rage.predictDamage(name, hitbox, dist, armored)
    local w = Rage.WEPS[name]
    if w == nil then return nil end
    local d = w.dmg * (w.mult[hitbox] or 1) * w.rm ^ ((dist or 0) / 34.7)
    if armored and hitbox ~= 6 and hitbox ~= 7 then d = d * w.ar * 0.5 end
    return math_floor(d)
end
function Rage.targetDist()
    local ts = Resolver.target
    if ts == nil or ts.pos == nil then return nil end
    local ok, p = pcall(rootPosition)
    if not ok or p == nil then return nil end
    local dx, dy, dz = ts.pos.X - p.X, ts.pos.Y - p.Y, ts.pos.Z - p.Z
    return math.sqrt(dx * dx + dy * dy + dz * dz)
end
function Rage.learn(hitbox, damage, hpLeft)
    if type(damage) ~= "number" or damage <= 0 then return end
    if type(hpLeft) ~= "number" or hpLeft <= 0 then return end
    if not isBody(hitbox) then return end
    local name = Rage.wepName
    if name == "" then return end
    local avg = Rage.bodyDmg[name]
    if avg == nil then
        Rage.bodyDmg[name] = damage
        Rage.bodyN[name] = 1
    else
        Rage.bodyDmg[name] = avg + (damage - avg) * 0.35
        Rage.bodyN[name] = Rage.bodyN[name] + 1
    end
end

function Rage.release()
    local R = Rage
    if R.hc ~= nil and R.canHc then pcall(rage.override_hitchance, nil) end
    if R.md ~= nil and R.canMd then pcall(rage.override_min_damage, nil) end
    if R.fb and R.canFB then pcall(rage.override_force_baim, false) end
    if R.fs and R.canFS then pcall(rage.override_force_safe_point, false) end
    R.hc = nil
    R.md = nil
    R.force = nil
    R.peek = false
    R.fb = false
    R.fs = false
end

local ADAPT_MODE = {
    { "Center", "Skitter", "3-Way", "Offset", "Center" },
    { "Skitter", "Center", "Sway", "Center", "3-Way" },
    { "Sway", "3-Way", "Center", "Skitter", "Skitter" },
    { "Offset", "Random", "Skitter", "Sway", "Center" },
}
local ADAPT_RANGE = {
    { 28, 36, 24, 22, 40 },
    { 30, 34, 26, 20, 38 },
    { 26, 36, 22, 20, 40 },
    { 24, 32, 24, 18, 36 },
}
local PANIC_MODES = { "Skitter", "Random", "3-Way", "Center", "5-Way" }

local AAC = {}
-- Exploit layer tables are declared here so AA.release and aaReset, which are
-- defined above the implementation, can still reach them.
local EXT, ARES, ASYM = {}, {}, {}

Contention = {
    takeovers = 0,
    foreignYaw = 0,
    foreignForce = 0,
    foreignPitch = 0,
    foreignAA = 0,
    lastForeignAt = 0,
    foreignName = nil,
    foreignKey = nil,
}

Contention.AAC = AAC

function Contention.claim(p)
    if plist_set == nil then return false end
    local ok = true
    local okG, cur = pcall(plist_get, p, K_FORCE)
    if not okG or cur ~= true then
        if not pcall(plist_set, p, K_FORCE, true) then ok = false end
    end
    local okO, off = pcall(plist_get, p, K_OFF)
    if okO and type(off) == "number" and math_abs(off) > 1 then
        pcall(plist_set, p, K_OFF, 0)
    end
    return ok
end

local function aaInvalidate()
    local C = AAC
    C.body, C.limL, C.limR = nil, nil, nil
    C.yawD, C.yawB, C.inv = nil, nil, nil
    C.mod, C.off, C.pitch = nil, nil, nil
    C.fp, C.fpa, C.ext = nil, nil, nil
    C.flOn, C.flLim, C.flVar = nil, nil, nil
end
aaInvalidate()

function Contention.aaCheck(now)
    if Contention.evaluate == nil or not Contention.evaluate() then return false end
    Contention.foreignAA = (Contention.foreignAA or 0) + 1
    Contention.lastForeignAt = now
    Contention.takeovers = Contention.takeovers + 1
    local C = AAC
    local W = Contention.want
    if type(W.limL) == "number" then C.limL, C.limR = nil, nil end
    if type(W.off) == "number" then C.off = nil end
    if type(W.pitch) == "number" then C.pitch = nil end
    if type(W.fp) == "number" then C.fp = nil end
    if type(W.ext) == "number" then C.ext = nil end
    if W.inv ~= nil then C.inv = nil end
    return true
end

function Contention.evaluate()
    local W = Contention.want
    if W == nil then return false end
    local bad = false
    if type(W.limL) == "number" and has(aa, "get_desync_limits") then
        local ok, l, r = pcall(aa.get_desync_limits)
        if ok and type(l) == "number" and type(r) == "number" then
            if math_abs(l - W.limL) > 2 or math_abs(r - (W.limR or W.limL)) > 2 then bad = true end
        end
    end
    if type(W.off) == "number" and has(aa, "get_yaw_offset") then
        local ok, v = pcall(aa.get_yaw_offset)
        if ok and type(v) == "number" and math_abs(wrap180(v - W.off)) > 3 then bad = true end
    end
    if type(W.pitch) == "number" and has(aa, "get_pitch") then
        local ok, v = pcall(aa.get_pitch)
        if ok and type(v) == "number" and math_abs(v - W.pitch) > 3 then bad = true end
    end
    if type(W.fp) == "number" and API3.getfp ~= nil then
        local ok, v = pcall(API3.getfp)
        if ok and type(v) == "number" and math_abs(v - W.fp) > 3 then bad = true end
    end
    if type(W.ext) == "number" and API3.getext ~= nil then
        local ok, v = pcall(API3.getext)
        if ok and type(v) == "number" and math_abs(v - W.ext) > 3 then bad = true end
    end
    return bad
end

function Contention.afterWrite()
    return Contention.evaluate()
end

local function setBodyYaw(v)
    local C = AAC
    local W = Contention.want
    if W ~= nil then W.body = v end
    if C.body ~= v then
        C.body = v
        aa.override_body_yaw(v)
    end
end

function Contention.reassertAA()
    local W = Contention.want
    if W == nil then return end
    local wrote = false
    if type(W.limL) == "number" then
        pcall(aa.override_desync_limits, W.limL, W.limR or W.limL)
        wrote = true
    end
    if type(W.off) == "number" then
        pcall(aa.override_yaw_offset, W.off)
        wrote = true
    end
    if type(W.pitch) == "number" then
        pcall(aa.override_pitch, W.pitch)
        wrote = true
    end
    if W.inv ~= nil then
        pcall(aa.override_inverter, W.inv)
        wrote = true
    end
    if W.body ~= nil then
        pcall(aa.override_body_yaw, W.body)
        wrote = true
    end
    if type(W.fp) == "number" and API3.setfp ~= nil then
        pcall(API3.setfp, W.fp)
        wrote = true
    end
    if type(W.ext) == "number" and API3.setext ~= nil then
        pcall(API3.setext, W.ext)
        wrote = true
    end
    if wrote then Contention.reasserts = (Contention.reasserts or 0) + 1 end
    local C = AAC
    if type(W.limL) == "number" then C.limL, C.limR = W.limL, W.limR end
    if type(W.off) == "number" then C.off = W.off end
    if type(W.pitch) == "number" then C.pitch = W.pitch end
    if W.inv ~= nil then C.inv = W.inv end
    if W.body ~= nil then C.body = W.body end
    if type(W.fp) == "number" then C.fp = W.fp end
    if type(W.ext) == "number" then C.ext = W.ext end
end

Contention.want = { limL = nil, limR = nil, off = nil, pitch = nil, inv = nil, body = nil }

local function setLimits(l, r)
    -- This build of the engine clamps body yaw limits to 84 degrees.
    if type(l) == "number" then l = clamp(l, 0, 84) end
    if type(r) == "number" then r = clamp(r, 0, 84) end
    local C = AAC
    local W = Contention.want
    if W ~= nil then W.limL, W.limR = l, r end
    if C.limL ~= l or C.limR ~= r then
        C.limL, C.limR = l, r
        aa.override_desync_limits(l, r)
    end
end

local function setYaw(deg, base)
    local C = AAC
    if C.yawD ~= deg or C.yawB ~= base then
        C.yawD, C.yawB = deg, base
        aa.override_yaw(deg, base)
    end
end

local function setInverter(v)
    local C = AAC
    local W = Contention.want
    if W ~= nil then W.inv = v end
    if C.inv ~= v then
        C.inv = v
        aa.override_inverter(v)
    end
end

local function setModifier(m)
    local C = AAC
    if C.mod ~= m then
        C.mod = m
        aa.override_yaw_modifier(m)
    end
end

local function setOffset(v)
    local C = AAC
    v = math_floor(v + 0.5)
    if v > 180 then v = v - 360 elseif v < -180 then v = v + 360 end
    local W = Contention.want
    if W ~= nil then W.off = v end
    if C.off ~= v then
        C.off = v
        aa.override_yaw_offset(v)
    end
end

local function setFakePitch(v)
    local C = AAC
    local W = Contention.want
    if W ~= nil then W.fp = v end
    if C.fp ~= v then
        C.fp = v
        if API3.setfp ~= nil then pcall(API3.setfp, v) end
    end
end

local function setFakePitchAngle(v)
    local C = AAC
    if C.fpa ~= v then
        C.fpa = v
        if API3.setfpa ~= nil then pcall(API3.setfpa, v) end
    end
end

local function setExtended(v)
    local C = AAC
    local W = Contention.want
    if W ~= nil then W.ext = v end
    if C.ext ~= v then
        C.ext = v
        if API3.setext ~= nil then pcall(API3.setext, v) end
    end
end

local function setPitch(p)
    local C = AAC
    local expected, sent = nil, p
    if type(p) == "number" then
        expected = clamp(p, -70, 70)
        -- The engine interprets numbers <= 1.6 as radians, not degrees.
        sent = math_abs(expected) <= 1.6 and math.rad(expected) or expected
    elseif p == "Up" then expected = 89
    elseif p == "Down" then expected = -89
    elseif p == "Zero" then expected = 0 end
    local W = Contention.want
    if W ~= nil then W.pitch = expected end
    if C.pitch ~= p then
        aa.override_pitch(sent)
        C.pitch = p
    end
end

function Contention.clearWant()
    local W = Contention.want
    if W == nil then return end
    W.limL, W.limR, W.off, W.pitch, W.inv, W.body = nil, nil, nil, nil, nil, nil
    W.fp, W.ext = nil, nil
end

function aaReset()
    if has(aa, "reset") then pcall(aa.reset) end
    if Contention.clearWant ~= nil then Contention.clearWant() end
    aaInvalidate()
    AA.poison = nil
    AA.lbyNext = nil
    AA.extStill, AA.extLeak = nil, nil
    AA.arNext, AA.arJam, AA.arPoisonUntil = nil, nil, nil
    if AA.asymOwned then ASYM.release(AA) end
end

-- A yaw pulse lasts until the next unchoked update, then returns to base yaw.
-- It is a best effort: the API does not prove remote or server observation.
function AA.release()
    local A = AA
    EXT.release(A)
    if A.arOn then ARES.release(A) end
    if A.asymOwned then ASYM.release(A) end
    A.extOwned = nil
    A.arSeed = nil
    A.extShotAt, A.shotPending = nil, nil
    -- Adaptive pitch forgets its pose so the next enable starts from scratch.
    A.adapt, A.adaptTick, A.adaptAlt, A.visPitchTag, A.extLast = nil, nil, nil, nil, nil
    if A.owned or A.lagOwned then
        A.owned = false
        A.lagOwned = false
        aaReset()
        setFakePitch(nil)
        setFakePitchAngle(nil)
        setExtended(nil)
    end
end

local function localMoveState()
    if not State.grounded then return 5 end
    if State.duck then return 4 end
    local speed = State.speed
    if speed <= 0.4 then return 1 end
    if speed <= 6 then return 3 end
    return 2
end

local function manualSide(A)
    if not cfg.aa_manual then
        A.mready = false
        A.manual = 0
        return 0
    end
    local byKey = Menu.byKey
    if byKey.aa_left.live == 0 or byKey.aa_right.live == 0 then return A.manual end
    local l, r = Bind.aa_left == true, Bind.aa_right == true
    if l then Me.binds.left = (Me.binds.left or 0) + 1 end
    if r then Me.binds.right = (Me.binds.right or 0) + 1 end
    if A.mready then
        if l ~= A.kl then A.manual = A.manual == 1 and 0 or 1 end
        if r ~= A.kr then A.manual = A.manual == 2 and 0 or 2 end
    else
        A.mready = true
    end
    A.kl = l
    A.kr = r
    return A.manual
end

local function jitter(A, mode, r, tickN)
    if mode == "Spin" then return wrap180(tickN * 12) end
    if mode == "Off" or r <= 0 then return 0 end
    if mode == "Center" then
        return A.pkt % 2 == 0 and r or -r
    elseif mode == "Offset" then
        return A.pkt % 2 == 0 and r or 0
    elseif mode == "3-Way" then
        return (tickN % 3 - 1) * r
    elseif mode == "5-Way" then
        return (tickN % 5 - 2) * r * 0.5
    elseif mode == "Skitter" then
        local last = A.skit
        local first = math_random(1, 2) == 1
        local v
        if last == -1 then
            v = first and 0 or 1
        elseif last == 0 then
            v = first and -1 or 1
        else
            v = first and -1 or 0
        end
        A.skit = v
        return v * r
    elseif mode == "Sway" then
        return math_sin(tickN * 0.3) * r
    elseif mode == "Random" then
        return (math_random() * 2 - 1) * r
    elseif mode == "Sawtooth" then
        return -r + 2 * r * (tickN % 12) / 11
    elseif mode == "Burst" then
        return math_floor(tickN / 8) % 2 == 0 and r or -r
    elseif mode == "Zigzag" then
        local k = tickN % 4
        if k == 0 then return -r end
        if k == 1 then return r / 3 end
        if k == 2 then return -r / 3 end
        return r
    elseif mode == "Noise" then
        local v = A.walk + (math_random() * 2 - 1) * r * 0.5
        if v > r then v = r elseif v < -r then v = -r end
        A.walk = v
        return v
    elseif mode == "Step-hold" then
        if tickN >= A.stepUntil or tickN < A.stepUntil - 16 then
            A.stepVal = (math_random() * 2 - 1) * r
            A.stepUntil = tickN + math_random(2, 8)
        end
        return A.stepVal
    end
    return 0
end

local function safeMag()
    if math_random(1, 8) == 1 then return 72 end
    return math_random(14, 44)
end

local function lagValue(A, choking)
    local hi = cfg.fl_limit
    local lo = math_floor(hi / 3)
    if lo < 1 then lo = 1 end
    local m = cfg.fl_mode
    if m == "Static" then
        return hi, 0
    elseif m == "Random" then
        return math_random(lo, hi), 30
    elseif m == "Fluctuate" then
        if A.flPrev and not choking then A.flFlip = not A.flFlip end
        A.flPrev = choking
        return A.flFlip and hi or lo, 20
    end
    return State.speed > 5 and hi or lo, 25
end

local function setLag(A, lag, var)
    local C = AAC
    local on = lag > 0
    if C.flOn ~= on then
        C.flOn = on
        aa.override_fake_lag(on)
    end
    if C.flLim ~= lag then
        C.flLim = lag
        aa.override_fake_lag_limit(lag)
    end
    if A.canVar then
        var = math_floor((var or 0) / 10 + 0.5) * 10
        if var > 100 then var = 100 elseif var < 0 then var = 0 end
        if C.flVar ~= var then
            C.flVar = var
            aa.override_fake_lag_variability(var)
        end
    else
        C.flVar = nil
    end
    A.lag = lag
    A.lagOwned = true
end

local function localDefensive()
    if has(aa, "get_info") then
        local ok, info = pcall(aa.get_info)
        if ok and type(info) == "table" and info.defensive == true then return true end
    end
    if has(rage, "is_double_tap_shifting") then
        local ok, v = pcall(rage.is_double_tap_shifting)
        if ok and v == true then return true end
    end
    if has(rage, "is_dt_shifting") then
        local ok, v = pcall(rage.is_dt_shifting)
        if ok and v == true then return true end
    end
    return false
end

local function localViewYaw()
    if has(client, "get_pitch_yaw") then
        local ok, _, y = pcall(client.get_pitch_yaw)
        if ok and type(y) == "number" then return y end
    end
    if has(client, "get_camera_angles_deg") then
        local ok, _, y = pcall(client.get_camera_angles_deg)
        if ok and type(y) == "number" then return y end
    end
    if has(aa, "get_info") then
        local ok, info = pcall(aa.get_info)
        if ok and type(info) == "table" and type(info.real_yaw) == "number" then return info.real_yaw end
    end
    return nil
end

-- Select the profile first, then resolve dynamic pitch modes for every tick.
-- Adaptive pitch is a bounded heuristic, not a model. Pitch decides where the
-- head hitbox sits relative to the enemy line of fire, so the rule is simple:
-- drop the head when they look down at us, raise it when they look up, and
-- alternate the two on level ground so a pre-aim on either pose misses.
function AA.adaptivePitch(tickN)
    local A = AA
    if A.adaptTick == nil or tickN < A.adaptTick or tickN - A.adaptTick >= 20 then
        A.adaptTick = tickN
        local dy = nil
        local tgt = Resolver ~= nil and Resolver.target or nil
        if tgt ~= nil and tgt.player ~= nil and get_hitbox ~= nil then
            local okE, head = pcall(get_hitbox, tgt.player, "head")
            if okE and isVec(head) then
                local hx, hy = Me.head(tickN / 64)
                if hx ~= nil and type(hy) == "number" then dy = head.Y - hy end
            end
        end
        local want
        if State.grounded == false then
            want = "Zero"
        elseif dy == nil then
            want = A.adaptAlt and "Up" or "Down"
            A.adaptAlt = not A.adaptAlt
        elseif dy > 1.2 then
            want = "Down"
        elseif dy < -1.2 then
            want = "Up"
        else
            want = A.adaptAlt and "Up" or "Down"
            A.adaptAlt = not A.adaptAlt
        end
        A.adapt = want
    end
    return A.adapt or "Down"
end

-- Compact tag for the indicator line so the pitch pose is visible at a glance.
function AA.pitchTag(v)
    if type(v) == "number" then
        if v <= -20 then return "v" end
        if v >= 20 then return "^" end
        return "~"
    end
    if v == "Down" then return "v" end
    if v == "Up" then return "^" end
    if v == "Zero" then return nil end
    return "~"
end

function AA.pitchValue(mode, tickN)
    if mode == "Adaptive" then return AA.adaptivePitch(tickN) end
    if mode == "Jitter" then return tickN % 2 == 0 and 70 or -70 end
    if mode == "Random" then return math_random(-70, 70) end
    if mode == "Sweep" then return -70 + (tickN * 6) % 141 end
    if mode == "Up" or mode == "Down" or mode == "Zero" then return mode end
    return "Down"
end

-- =====================================================================
-- Exploit layer v2
-- Three modules replace the previous pile of one-off yaw tricks:
--   EXT  -- extended yaw (body lean / roll) driven by context
--   ARES -- anti-resolver: aperiodic side + magnitude schedule, poison
--           windows, instant reroll on damage, brute-force jam
--   ASYM -- asymmetric desync: real and fake body angles deliberately differ
-- Everything here goes through documented engine calls and always restores
-- engine state on release.
-- =====================================================================
-- Lehmer generator. The anti-resolver needs an irregular schedule that does not
-- depend on the engine RNG state, and the product stays inside double
-- precision.
local function arRnd(A)
    local s = A.arSeed
    if type(s) ~= "number" or s < 1 then s = 7919 end
    s = (s * 48271) % 2147483647
    A.arSeed = s
    return s / 2147483647
end

-------------------------------------------------------------------- EXT
function EXT.release(A)
    A.extStill = nil
    A.extLeak = nil
    A.extLeakAt = nil
    A.extShotAt = nil
end

-- Which shoulder is hidden from the current target. Same probe the old
-- freestanding helper used, but kept local to the lean module.
local function extLeak(A, tickN, now)
    if traceLib == nil or tickN < (A.extLeakAt or 0) then return end
    A.extLeakAt = tickN + 12
    A.extLeak = nil
    local tgt = Resolver ~= nil and Resolver.target or nil
    if tgt == nil or tgt.player == nil or get_hitbox == nil then return end
    local okE, eye = pcall(get_hitbox, tgt.player, "head")
    if not okE or not isVec(eye) then return end
    local hx, hy, hz = Me.head(now)
    if hx == nil then return end
    local dx, dz = hx - eye.X, hz - eye.Z
    local len = math_sqrt(dx * dx + dz * dz)
    if len < 1 then return end
    local rx, rz = -dz / len * 1.6, dx / len * 1.6
    local okL, fL = pcall(traceLib.line, eye, Vector3.new(hx - rx, hy, hz - rz))
    local okR, fR = pcall(traceLib.line, eye, Vector3.new(hx + rx, hy, hz + rz))
    if okL and okR and type(fL) == "number" and type(fR) == "number"
        and math_abs(fL - fR) > 0.06 then
        A.extLeak = fL < fR and -1 or 1
    end
end

function EXT.value(A, tickN, now, inv, magMax)
    if cfg.ext_on ~= true then return nil end
    local amount = tonumber(cfg.ext_amount) or 70
    amount = clamp(amount, 0, 100)
    local mode = cfg.ext_mode or "Static"
    local rate = tonumber(cfg.ext_rate) or 4
    if rate < 1 then rate = 1 end
    local side = inv and 1 or -1
    local base = amount
    if mode == "Desync sync" then
        -- Lean into the fake side. The fake body overlaps the chest from the
        -- enemy point of view, so a resolver that pins our feet yaw aims at
        -- empty space next to us.
        local m = (magMax or 60) / 84
        if m > 1 then m = 1 end
        base = amount * side * (0.55 + 0.45 * m)
    elseif mode == "Breath" then
        base = amount * math_sin(now * (0.6 + rate * 0.18) * 6.2831853)
    elseif mode == "Shot kick" then
        local win = (tonumber(cfg.ext_shot_ms) or 220) / 1000
        local since = A.extShotAt ~= nil and (now - A.extShotAt) or 99
        if since >= 0 and since <= win then
            local u = since / win
            base = amount * side * (1 - u * u)
        else
            base = amount * side * 0.15
        end
    elseif mode == "Anti-peek" then
        extLeak(A, tickN, now)
        if A.extLeak == nil then
            base = amount * side * 0.2
        else
            base = amount * A.extLeak
        end
    elseif mode == "Windup" then
        local still = (State.speed or 0) < 1.2 and State.grounded ~= false
        if still then
            if A.extStill == nil then A.extStill = now end
            local u = math_min(1, (now - A.extStill) / 1.2)
            base = amount * side * u
        else
            A.extStill = nil
            base = amount * side * 0.25
        end
    end
    -- Quantise to 2% steps: the engine call is deduplicated anyway, but the
    -- jam windows change the magnitude every tick and this keeps the number of
    -- native writes down without a visible difference.
    base = clamp(base, -100, 100)
    return math_floor(base / 2 + 0.5) * 2
end

------------------------------------------------------------------- ARES
function ARES.release(A)
    A.arNext = nil
    A.arJam = nil
    A.arPoisonUntil = nil
    A.arMagL, A.arMagR = nil, nil
    A.arOn = false
end

function ARES.apply(A, tickN, sent, now, inv, limL, limR)
    if cfg.ares_on ~= true then
        if A.arOn then ARES.release(A) end
        return inv, limL, limR
    end
    A.arOn = true
    if type(A.arSeed) ~= "number" then
        A.arSeed = 104729 + math_floor((now * 1000) % 65521)
    end
    local strength = clamp(tonumber(cfg.ares_strength) or 70, 0, 100)
    local base = math_floor(tonumber(cfg.ares_period) or 9)
    if base < 2 then base = 2 end
    -- Taking damage tells us exactly where the enemy is aiming. Reroll
    -- immediately and jam the magnitudes for a moment.
    local hp = State.hp
    if cfg.ares_snap == true and type(hp) == "number" and A.arHp ~= nil
        and hp < A.arHp - 0.5 then
        A.arNext = tickN
        A.arJam = tickN + 16
    end
    if type(hp) == "number" then A.arHp = hp end
    if A.arJam ~= nil and tickN >= A.arJam then A.arJam = nil end

    if sent or cfg.ares_hold ~= true then
        if tickN >= (A.arNext or 0) then
            local r = arRnd(A)
            local step = base + math_floor(r * 4)
            if r > 0.88 then step = step * 2 end
            A.arNext = tickN + step
            inv = arRnd(A) < 0.5
            local lo = 40 + math_floor((100 - strength) * 0.30)
            local hi = 84 - math_floor((100 - strength) * 0.05)
            if hi < lo + 6 then hi = lo + 6 end
            local m1 = lo + math_floor(arRnd(A) * (hi - lo + 1))
            local m2 = lo + math_floor(arRnd(A) * (hi - lo + 1))
            if cfg.ares_poison == true and A.arPoisonUntil == nil
                and arRnd(A) < 0.18 and tickN >= (A.arNextPoison or 0) then
                local ms = tonumber(cfg.ares_poison_ms) or 240
                A.arPoisonUntil = tickN + math_max(2, math_floor(ms / 15.6))
                A.arNextPoison = tickN + 160 + math_floor(arRnd(A) * 220)
            end
            if A.arPoisonUntil ~= nil and tickN < A.arPoisonUntil then
                -- Near-zero desync for a moment: a resolver that learns from
                -- misses starts believing we have no AA at all.
                m1 = math_floor(arRnd(A) * 7)
                m2 = math_floor(arRnd(A) * 7)
            elseif A.arPoisonUntil ~= nil then
                A.arPoisonUntil = nil
                inv = arRnd(A) < 0.5
                m1, m2 = hi, hi
            end
            A.arMagL, A.arMagR = m1, m2
        end
        if A.arJam ~= nil then
            -- Brute-force jam: the magnitude changes every tick, so an enemy
            -- brute ladder never receives the same answer twice in a row.
            A.arMagL = 40 + math_floor(arRnd(A) * 45)
            A.arMagR = 40 + math_floor(arRnd(A) * 45)
            if tickN % 2 == 0 then inv = not inv end
        end
    end
    if A.arMagL ~= nil then limL = clamp(A.arMagL, 0, 84) end
    if A.arMagR ~= nil then limR = clamp(A.arMagR, 0, 84) end
    return inv, limL, limR
end

------------------------------------------------------------------- ASYM
function ASYM.release(A)
    if A.asymOwned then
        A.asymOwned = false
        A.asymReal, A.asymFake = nil, nil
        if has(aa, "override_desync") then pcall(aa.override_desync, nil, nil) end
    end
end

-- Real and fake body angles are set explicitly and on purpose differ. Every
-- resolver model in circulation assumes |real| == |fake| == limit, so the
-- resolved angle lands between the two and misses both.
function ASYM.apply(A, tickN, now, inv)
    if cfg.asym_on ~= true then
        if A.asymOwned then ASYM.release(A) end
        return false
    end
    if not has(aa, "override_desync") then return false end
    local mode = cfg.asym_mode or "Skew"
    local r = clamp(tonumber(cfg.asym_real) or 22, 0, 86)
    local f = clamp(tonumber(cfg.asym_fake) or 84, 0, 86)
    if mode == "Mirror" then
        local per = math_floor(tonumber(cfg.asym_period) or 8)
        if per < 1 then per = 1 end
        if math_floor(tickN / per) % 2 == 0 then r, f = f, r end
    elseif mode == "Creep" then
        local t = (now * 0.35) % 1
        r = math_floor(86 * t + 0.5)
    end
    local side = inv and 1 or -1
    local realDeg = side * r
    local fakeDeg = -side * f
    if A.asymReal ~= realDeg or A.asymFake ~= fakeDeg then
        if not pcall(aa.override_desync, realDeg, fakeDeg) then return A.asymOwned == true end
        A.asymReal, A.asymFake = realDeg, fakeDeg
    end
    A.asymOwned = true
    return true
end

function aaTickBody(now, tickN)
    local A = AA
    if Contention ~= nil then Contention.bodyRuns = (Contention.bodyRuns or 0) + 1 end
    if A.shotPending then
        A.extShotAt = now
        A.shotPending = false
    end
    local ownOn = cfg.ares_on == true or cfg.asym_on == true or cfg.ext_on == true
    local on = (cfg.aa == true or ownOn) and A.ok
    local lagOn = cfg.fl == true and A.canLag

    if (A.owned and not on) or (A.lagOwned and not lagOn) then
        A.owned = false
        A.lagOwned = false
        aaReset()
    end
    local lagOwn = lagOn and (not A.lagOwned or A.lagReemit == true)
    if not on then
        A.mready = false
        A.manual = 0
        if A.asymOwned then ASYM.release(A) end
        EXT.release(A)
        if A.arOn then ARES.release(A) end
        if not lagOn then return end
    end

    local choking = false
    if A.canChoke then choking = aa.is_fake_lag_choking() == true end
    local sent = not choking
    if sent then A.pkt = A.pkt + 1 end
    local target = hasTarget()

    local lag = 0
    if lagOwn then A.lagReemit = nil end
    if lagOn then
        local var
        if cfg.fl_mode == "Random" and not lagOwn and A.flRandom ~= nil
            and tickN - (A.flRandomAt or 0) < 4 and tickN >= (A.flRandomAt or 0) then
            lag, var = A.flRandom, A.flRandomVar
        else
            lag, var = lagValue(A, choking)
            if cfg.fl_mode == "Random" then
                A.flRandom, A.flRandomVar, A.flRandomAt = lag, var, tickN
            end
        end
        if cfg.fl_cut and lag > 2 and target then lag = 2 end
        setLag(A, lag, var)
    end
    if not on then return end

    if not A.owned then
        A.owned = true
        A.since = tickN
        A.checked = false
        A.hp = State.hp
        A.reroll = true
    end

    local tgt = Resolver.target
    local raw = localMoveState()
    if raw == A.cand then
        A.candN = A.candN + 1
    else
        A.cand = raw
        A.candN = 1
    end
    if A.candN >= 3 then A.st = raw end
    local st = A.st

    local hp = State.hp
    if A.hp ~= nil and hp > 0 and hp < A.hp - 0.5 then
        A.variant = A.variant % 4 + 1
        if cfg.aa_brute then
            A.panicUntil = tickN + 48
            A.panicMode = math_random(1, #PANIC_MODES)
            A.side = not A.side
            A.reroll = true
        end
    end
    A.hp = hp
    if Contention ~= nil then Contention.reachedWriters = (Contention.reachedWriters or 0) + 1 end
    if Contention ~= nil and Contention.reassertAA ~= nil and Contention.want ~= nil
        and Contention.want.off ~= nil and tickN % 2 == 0
        and Contention.evaluate ~= nil and Contention.evaluate() then
        Contention.reassertAA()
    end
    if Contention.aaCheck ~= nil and tickN % 4 == 0 then
        Contention.aaCheck(now)
    end
    local panic = cfg.aa_brute and tickN < A.panicUntil and tickN >= A.panicUntil - 48

    local defActive, defPfx = false, nil
    if cfg.aa_def == true then
        if State.grounded == false then
            defPfx = "aa_air_"
        elseif (Rage ~= nil and Rage.peek == true) or (tgt ~= nil and (State.speed or 0) > 8) then
            defPfx = "aa_peek_"
        end
        defActive = defPfx ~= nil
    end

    local mode, range = cfg.aa_yaw, cfg.aa_range
    if defActive then
        mode = cfg[defPfx .. "yaw"]
        range = cfg[defPfx .. "range"]
    end
    if mode == "Adaptive" then
        mode = ADAPT_MODE[A.variant][st]
        range = ADAPT_RANGE[A.variant][st]
    end
    if panic then
        mode = PANIC_MODES[A.panicMode]
        if range < 30 then range = 30 end
    end
    local jv = jitter(A, mode, range, tickN)
    local manual = manualSide(A)
    if manual ~= 0 then
        local left = cfg.aa_swap and 90 or -90
        jv = manual == 1 and left or -left
    end
    if cfg.def_breaker == true and localDefensive() then
        A.brkDir = A.brkDir or 1
        if math_random(0, 1) == 1 then A.brkDir = -A.brkDir end
        local ty = tgt ~= nil and tgt.yaw or nil
        local ly = localViewYaw()
        if type(ty) == "number" and type(ly) == "number" then
            jv = clamp(wrap180(ty - ly) * A.brkDir + math_random(-50, 50) + math_random(-15, 15), -180, 180)
        else
            jv = clamp(math_random(-180, 180) * A.brkDir + math_random(-15, 15), -180, 180)
        end
    end

    local pitchMode = defActive and cfg[defPfx .. "pitch"] or cfg.aa_pitch
    local pitch = AA.pitchValue(pitchMode, tickN)

    local body = cfg.aa_body
    if defActive then body = cfg[defPfx .. "body"] end
    local limL, limR = 60, 60
    if panic then
        A.side = math_random(0, 1) == 1
        limL, limR = safeMag(), safeMag()
    elseif body == "Static" then
        A.side = Bind.aa_invert == true
        limL, limR = 58, 58
    elseif body == "Opposite" then
        if jv > 0 then A.side = true elseif jv < 0 then A.side = false end
    elseif body == "Jitter" then
        if sent then A.side = not A.side end
    elseif body == "Random" then
        if sent or A.reroll then
            A.side = math_random(0, 1) == 1
            A.magL = math_random(20, 86)
            A.magR = math_random(20, 86)
        end
        limL, limR = A.magL, A.magR
    elseif body == "LBY" then
        -- Approximate a standing LBY-style cycle; this is not a server LBY command.
        limL, limR = 84, 84
        if State.grounded ~= false and (State.speed or 0) < 1.2 then
            if A.lbyNext == nil then A.lbyNext = now + 0.22 end
            if now >= A.lbyNext then
                A.side = not A.side
                A.lbyNext = now + 1.1
            end
        else
            A.lbyNext = nil
        end
    elseif body == "Poison" then
        if sent or A.reroll then
            A.poison = not A.poison
            A.side = math_random(0, 1) == 1
            A.magL = A.poison and math_random(70, 86) or math_random(0, 8)
        end
        limL, limR = A.magL, A.magL
    else
        if sent or A.reroll then
            A.magL = safeMag()
            A.magR = safeMag()
            if math_random() < 0.7 then A.side = not A.side end
        end
        limL, limR = A.magL, A.magR
    end
    A.reroll = false
    local inv = A.side
    if body ~= "LBY" then A.lbyNext = nil end

    -- Anti-resolver owns side and magnitudes when enabled.
    inv, limL, limR = ARES.apply(A, tickN, sent, now, inv, limL, limR)

    -- The game's set_manual does not enable manual mode, so compose pose
    -- directly with the builder yaw. Explicit manual binds take priority.
    if cfg.aa_pose == true and manual == 0 then
        local side = cfg.aa_pose_side
        if side == "Adaptive" then
            side = inv and "Right" or "Left"
        end
        A.poseEffective = side
        if side == "Left" then jv = -90
        elseif side == "Right" then jv = 90
        elseif side == "Back" then jv = 0 end
    else
        A.poseEffective = nil
    end

    setBodyYaw(true)
    setYaw(180, "camera")
    setModifier("Disabled")
    if cfg.asym_on == true then
        setLimits(84, 84)
    else
        setLimits(limL, limR)
    end
    setInverter(inv)
    setOffset(wrap180(jv))
    -- Air profile wins over optional pitch effects while airborne.
    local airPitch = cfg.aa_def == true and State.grounded == false
    local pitchNow
    if airPitch then
        pitchNow = AA.pitchValue(cfg.aa_air_pitch, tickN)
    else
        pitchNow = pitch
    end
    setPitch(pitchNow)

    -- Asymmetric desync takes over the desync geometry: it writes explicit real
    -- and fake angles, so the limits are opened up first.
    local asymOwned = false
    if cfg.asym_on == true then
        asymOwned = ASYM.apply(A, tickN, now, inv)
    elseif A.asymOwned then
        ASYM.release(A)
    end

    do
        local fp = nil
        if cfg.aa_fakepitch then
            local m = cfg.aa_fp_mode
            if m == "Up" then
                fp = 70
            elseif m == "Zero" then
                fp = 0
            elseif m == "Jitter" then
                fp = (math_floor(tickN / 4) % 2 == 0) and 70 or -70
            elseif m == "Random" then
                if tickN % 8 == 0 or A.fpVal == nil then A.fpVal = math_random(-70, 70) end
                fp = A.fpVal
            else
                fp = -70
            end
        end
        setFakePitch(fp)
        if fp ~= nil then
            local fa = cfg.aa_fp_angle
            setFakePitchAngle(type(fa) == "number" and fa or 0)
        else
            setFakePitchAngle(nil)
        end
        local magMax = nil
        if type(limL) == "number" and type(limR) == "number" then
            magMax = math_max(limL, limR)
        end
        local ext = EXT.value(A, tickN, now, inv, magMax)
        if ext == nil and cfg.aa_lean then
            local lv = cfg.aa_lean_val
            ext = type(lv) == "number" and lv or 0
        end
        setExtended(ext)
        -- Published for the indicator gauge and the chat "aa" command.
        A.visPitchTag = AA.pitchTag(pitchNow)
        A.extLast = ext
    end
    A.visSide = inv == true
    A.visMag = math_max(type(limL) == "number" and limL or 0, type(limR) == "number" and limR or 0)
    if asymOwned then return end

    if not A.checked and tickN - A.since >= 64 then
        A.checked = true
        if has(aa, "get_yaw") then
            local ok, v = pcall(aa.get_yaw)
            if ok and type(v) == "number" and v ~= 180 then
                log("anti-aim: the engine reports yaw override " .. tostring(v) .. " instead of 180", 245, 196, 92)
            end
        end
    end
end

function AA.tick(now, tickN)
    local A = AA
    aaTickBody(now, tickN)
    if Contention == nil or Contention.afterWrite == nil then return end
    if tickN % 8 ~= 0 then return end
    if not Contention.afterWrite() then return end
    -- Reassert the computed state; never run the state machine twice in one tick.
    Contention.reassertAA()
    if Contention.afterWrite() then
        Contention.lostFrames = (Contention.lostFrames or 0) + 1
        Contention.hot = tickN + 128
    elseif Contention.hot ~= nil and tickN >= Contention.hot then
        Contention.hot = nil
    end
end

function Sound.apply()
    local S = Sound
    if has(sounds, "override_hitsound") then
        if cfg.sound then
            if not S.on or S.name ~= cfg.sound_name then
                S.on = true
                S.name = cfg.sound_name
                pcall(sounds.override_hitsound, cfg.sound_name, 1, 1)
            end
        elseif S.on then
            S.on = false
            S.name = nil
            if has(sounds, "reset_hitsound") then
                pcall(sounds.reset_hitsound)
            else
                pcall(sounds.override_hitsound, nil)
            end
        end
    end
    if has(sounds, "override_killsound") then
        if cfg.ksound then
            if not S.kon or S.kname ~= cfg.ksound_name then
                S.kon = true
                S.kname = cfg.ksound_name
                pcall(sounds.override_killsound, cfg.ksound_name, 1, 1)
            end
        elseif S.kon then
            S.kon = false
            S.kname = nil
            if has(sounds, "reset_killsound") then
                pcall(sounds.reset_killsound)
            else
                pcall(sounds.override_killsound, nil)
            end
        end
    end
end

function Sound.release()
    local S = Sound
    if S.on then
        S.on = false
        if has(sounds, "reset_hitsound") then pcall(sounds.reset_hitsound) else pcall(sounds.override_hitsound, nil) end
    end
    if S.kon then
        S.kon = false
        if has(sounds, "reset_killsound") then pcall(sounds.reset_killsound) else pcall(sounds.override_killsound, nil) end
    end
end

end

local HUD = {
    gui = nil, w = 1920, h = 1080, sizeAt = 0, inset = nil,
    menuOpen = false, nextMenu = 0, nextPoll = 0,
    scoped = false, inv = false, dt = 0, reload = false,
    canScope = has(weapon, "is_scoped"),
    canInv = has(aa, "get_inverter"),
    canDT = has(rage, "get_dt_charge") or has(rage, "get_double_tap_charge"),
    canReload = has(weapon, "is_reloading"),
}
local Drag = { list = {}, active = nil, wasDown = false }
local Watermark = {
    bar = nil, fade = {}, alpha = Anim.new(0), slide = Anim.new(-10), on = false, moved = false,
    stats = {}, frames = 0, time = 0, nextRefresh = 0,
    kx = "wm_x", ky = "wm_y", px = nil, py = nil, w = 150, h = 32, gx = 0, gy = 0,
    lastFps = -1, lastPing = -2, fpsRate = 0, pingRate = 0, hex = "FFFFFF",
}
local Indicators = {
    root = nil, on = false, next = 0, x = Anim.new(0), fillX = Anim.new(0), fillW = Anim.new(0),
    track = nil, trackOn = false, frac = -1, side = nil,
    lines = {}, text = {}, color = {}, shown = {}, palette = {}, transitions = {},
    scoped = false, inv = false,
}
local Arrows = { root = nil, on = false, bars = {}, state = { -1, -1 } }
local Cross = {
    root = nil, on = false, spin = 0, spinAt = 0, last = nil,
    fx = 0.5, fy = 0.5, tx = 0.5, ty = 0.5, follow = false, followAt = 0,
}
local Panel = {}
local Binds = { panel = nil, n = 0, next = 0, cheat = nil, cheatAt = 0, cheatOn = {} }
local Board = { panel = nil, next = 0 }
local Logs = { root = nil, pool = {}, list = {}, busy = 0 }
local DmgNum = { root = nil, pool = {}, cursor = 0, busy = 0 }
local TargetHud = {
    card = nil, on = false, s = nil, lostAt = 0, next = 0, placeAt = 0,
    kx = "th_x", ky = "th_y", px = nil, py = nil, w = 248, h = 70, gx = 0, gy = 0, moved = false, spot = nil,
    alpha = Anim.new(0), slide = Anim.new(14), bar = Anim.new(1),
    fade = {}, tName = "", tSub = "", tHp = "", tImg = "", frac = -1, rate = 0,
}
local Island = {
    root = nil, queue = {}, cur = nil, state = 0, t0 = 0, top = 66,
    aW = Anim.new(0), aY = Anim.new(4), aText = Anim.new(0), aDot = Anim.new(4),
}
local Screen = { root = nil, edges = {}, vigOn = false, aVig = Anim.new(0) }
local Intro = {
    active = false, t0 = 0, stage = 0, x0 = 0, x1 = 0, slotW = 0, fs = 100,
    aDim = Anim.new(0), aLift = Anim.new(1), aOpen = Anim.new(0),
}
do

local function guiSize()
    local size = HUD.gui.AbsoluteSize
    return size.X, size.Y
end

function HUD.size(now)
    if now >= HUD.sizeAt then
        HUD.sizeAt = now + 1
        local ok, w, h = pcall(guiSize)
        if not (ok and type(w) == "number" and type(h) == "number" and w > 100 and h > 100) then
            w, h = viewport()
        end
        HUD.w = w
        HUD.h = h
    end
    return HUD.w, HUD.h
end

function HUD.guiInset()
    if HUD.inset == nil then
        local ok, y = pcall(function()
            local topLeft = GuiService:GetGuiInset()
            return topLeft.Y
        end)
        if ok and type(y) == "number" and y >= 0 and y < 200 then HUD.inset = y else HUD.inset = 58 end
    end
    return HUD.inset
end

local function menuOpen()
    if has(ui, "is_menu_open") then
        local ok, open = pcall(ui.is_menu_open)
        if ok then return open == true end
    end
    return false
end

function HUD.menu(now)
    if now >= HUD.nextMenu then
        HUD.nextMenu = now + 0.1
        HUD.menuOpen = menuOpen()
        Menu.isOpen = HUD.menuOpen
        if Menu.isOpen then Menu.visDirty = true end
    end
    return HUD.menuOpen
end

function HUD.poll(now)
    if now < HUD.nextPoll then return end
    HUD.nextPoll = now + 0.07
    if HUD.canScope then
        local ok, scoped = pcall(weapon.is_scoped)
        HUD.scoped = ok and scoped == true
    end
    if HUD.canInv then
        local ok, inv = pcall(aa.get_inverter)
        HUD.inv = ok and inv == true
    end
    if HUD.canDT then
        local getCharge = has(rage, "get_dt_charge") and rage.get_dt_charge or rage.get_double_tap_charge
        local ok, charge = pcall(getCharge)
        if ok and type(charge) == "number" then HUD.dt = charge else HUD.dt = 0 end
    end
    if HUD.canReload then
        local ok, reloading = pcall(weapon.is_reloading)
        HUD.reload = ok and reloading == true
    end
end

function Drag.place(o, now)
    local pos = Menu.pos
    local x, y = pos[o.kx], pos[o.ky]
    if x == nil or y == nil then x, y = o.spot() end
    local sw, sh = HUD.size(now)
    local maxX, maxY = sw - o.w, sh - o.h
    if maxX < 0 then maxX = 0 end
    if maxY < 0 then maxY = 0 end
    x = clamp(x, 0, maxX)
    y = clamp(y, 0, maxY)
    if x ~= o.px or y ~= o.py then
        o.px = x
        o.py = y
        o.moved = true
    end
end

function Drag.step(now)
    local mx, my, down = pointer()
    local o = Drag.active
    if o ~= nil then
        if down and o.on then
            local sw, sh = HUD.size(now)
            local maxX, maxY = sw - o.w, sh - o.h
            if maxX < 0 then maxX = 0 end
            if maxY < 0 then maxY = 0 end
            local x = clamp(mx - o.gx, 0, maxX)
            local y = clamp(my - o.gy, 0, maxY)
            if x ~= o.px or y ~= o.py then
                o.px = x
                o.py = y
                o.moved = true
            end
        else
            Drag.active = nil
            local pos = Menu.pos
            pos[o.kx] = o.px
            pos[o.ky] = o.py
        end
    elseif down and not Drag.wasDown then
        local list = Drag.list
        for i = 1, #list do
            local c = list[i]
            if c.on and c.px ~= nil then
                local x0, y0 = c.px, c.py
                if mx >= x0 and mx <= x0 + c.w then
                    local hit = my >= y0 and my <= y0 + c.h
                    if not hit and Pointer.mode == 2 then
                        local shifted = my + HUD.guiInset()
                        hit = shifted >= y0 and shifted <= y0 + c.h
                    end
                    if hit then
                        Drag.active = c
                        c.gx = mx - x0
                        c.gy = my - y0
                        break
                    end
                end
            end
        end
    end
    Drag.wasDown = down
end

local function wmLabel(parent, order, size, text)
    return new("TextLabel", {
        BackgroundTransparency = 1,
        AutomaticSize = Enum.AutomaticSize.X,
        Size = UDim2.new(0, 0, 1, 0),
        Font = FONT_MEDIUM,
        TextSize = size,
        Text = text,
        TextColor3 = C_TEXT,
        TextTransparency = 1,
        TextXAlignment = Enum.TextXAlignment.Left,
        LayoutOrder = order,
    }, parent)
end

local function wmStat(content, key, order)
    local W = Watermark
    local divider = new("Frame", {
        Name = "Divider", Size = UDim2.new(0, 1, 0, 14), BackgroundColor3 = C_MUTED,
        BackgroundTransparency = 1, BorderSizePixel = 0, LayoutOrder = order,
    }, content)
    fadeAdd(W.fade, divider, "BackgroundTransparency", 0.7)
    local holder = new("Frame", {
        Name = key, BackgroundTransparency = 1, AutomaticSize = Enum.AutomaticSize.X,
        Size = UDim2.new(0, 0, 1, 0), LayoutOrder = order + 1,
    }, content)
    row(holder, 5)
    local dot = new("Frame", {
        Name = "Dot", Size = UDim2.new(0, 6, 0, 6), BackgroundColor3 = C_FAIR,
        BackgroundTransparency = 1, BorderSizePixel = 0, LayoutOrder = 1,
    }, holder)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, dot)
    fadeAdd(W.fade, dot, "BackgroundTransparency", 0)
    local value = wmLabel(holder, 2, 13, "")
    value.TextColor3 = C_MUTED
    fadeAdd(W.fade, value, "TextTransparency", 0)
    W.stats[key] = { dot = dot, value = value }
end

function Watermark.build(gui)
    local W = Watermark
    local fade = W.fade
    W.hex = hex(C_TEXT)

    local bar = new("Frame", {
        Name = "Watermark",
        AutomaticSize = Enum.AutomaticSize.X,
        Size = UDim2.new(0, 0, 0, 32),
        Position = UDim2.new(0, 16, 0, 66),
        BackgroundColor3 = WHITE,
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        Visible = false,
        ZIndex = 7,
    }, gui)
    new("UICorner", { CornerRadius = UDim.new(0, 10) }, bar)
    new("UIGradient", { Rotation = 270, Color = ColorSequence.new(C_BG0, C_BG1) }, bar)
    fadeAdd(fade, bar, "BackgroundTransparency", 0.04)

    local edge = new("UIStroke", {
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Color = WHITE, Thickness = 1, Transparency = 1,
    }, bar)
    W.edge = new("UIGradient", { Transparency = numSeq3(0.3, 0, 0.3) }, edge)
    fadeAdd(fade, edge, "Transparency", 0)

    local content = new("Frame", {
        Name = "Content", BackgroundTransparency = 1, AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.new(0, 0, 1, 0),
    }, bar)
    new("UIPadding", { PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 12) }, content)
    row(content, 8)

    local logo = new("Frame", {
        Name = "Logo", Size = UDim2.new(0, 20, 0, 20), BackgroundColor3 = WHITE,
        BackgroundTransparency = 1, BorderSizePixel = 0, LayoutOrder = 1,
    }, content)
    new("UICorner", { CornerRadius = UDim.new(0, 6) }, logo)
    W.logoGradient = new("UIGradient", { Rotation = 90 }, logo)
    fadeAdd(fade, logo, "BackgroundTransparency", 0)
    local glyph = new("TextLabel", {
        BackgroundTransparency = 1, Size = UDim2.new(1, 0, 1, 0), Font = FONT_BLACK, TextSize = 13,
        Text = string_sub(NAME, 1, 1), TextColor3 = WHITE, TextTransparency = 1,
    }, logo)
    fadeAdd(fade, glyph, "TextTransparency", 0)

    W.title = wmLabel(content, 2, 14, NAME)
    fadeAdd(fade, W.title, "TextTransparency", 0)
    local tag = wmLabel(content, 3, 11, string_upper(VERSION))
    tag.TextColor3 = C_MUTED
    fadeAdd(fade, tag, "TextTransparency", 0.35)

    wmStat(content, "fps", 10)
    wmStat(content, "ping", 20)

    W.bar = bar
    Drag.list[#Drag.list + 1] = W
    W.paint()
end

function Watermark.paint()
    local W = Watermark
    if W.bar == nil then return end
    W.edge.Color = colorSeq3(C_STROKE, Theme.accent, C_STROKE)
    W.logoGradient.Color = ColorSequence.new(Theme.light, Theme.deep)
end

local function topbarSpot()
    local inset = GuiService.TopbarInset
    return inset.Min.X, inset.Min.Y, inset.Width, inset.Height
end

function Watermark.spot()
    local x, y = 16, 66
    if GuiService then
        local ok, minX, minY, width, height = pcall(topbarSpot)
        if ok and type(minX) == "number" and type(width) == "number" and width > 200 and height >= 32 then
            x = math_floor(minX + 8)
            y = math_floor(minY + (height - 32) / 2)
        end
    end
    return x, y
end

local function latencyMs()
    if has(client, "latency") then
        local ok, seconds = pcall(client.latency)
        if ok and type(seconds) == "number" and seconds >= 0 then return math_floor(seconds * 1000 + 0.5) end
    end
    return -1
end

local function barWidth() return Watermark.bar.AbsoluteSize.X end

function Watermark.refresh(now)
    local W = Watermark
    local st = W.stats

    local fps = 0
    if W.time > 0 then fps = math_floor(W.frames / W.time + 0.5) end
    W.frames = 0
    W.time = 0
    if fps ~= W.lastFps then
        W.lastFps = fps
        st.fps.value.Text = fps .. " fps"
        local rate = fps >= 55 and 1 or (fps >= 30 and 2 or 3)
        if rate ~= W.fpsRate then
            W.fpsRate = rate
            st.fps.dot.BackgroundColor3 = rate == 1 and C_GOOD or (rate == 2 and C_FAIR or C_BAD)
        end
    end

    local ping = latencyMs()
    if ping ~= W.lastPing then
        W.lastPing = ping
        if ping < 0 then
            st.ping.value.Text = "n/a"
        else
            st.ping.value.Text = ping .. " ms"
        end
        local rate = ping < 0 and 2 or (ping <= 90 and 1 or (ping <= 180 and 2 or 3))
        if rate ~= W.pingRate then
            W.pingRate = rate
            st.ping.dot.BackgroundColor3 = rate == 1 and C_GOOD or (rate == 2 and C_FAIR or C_BAD)
        end
    end

    local okW, width = pcall(barWidth)
    if okW and type(width) == "number" and width > 40 then W.w = width end
    if Drag.active ~= W then Drag.place(W, now) end
end

function Watermark.render(now, dt)
    local W = Watermark
    local bar = W.bar
    if bar == nil then return end
    local want = cfg.wm == true and State.ready
    if want ~= W.on then
        W.on = want
        if want then
            bar.Visible = true
            W.nextRefresh = 0
            Anim.set(W.slide, -10)
            Anim.to(W.slide, 0, 0.5, 3, 0, now)
            Anim.to(W.alpha, 1, 0.4, 2, 0, now)
        else
            Anim.to(W.alpha, 0, 0.2, 2, 0, now)
        end
    end
    local a = W.alpha
    if a.dirty then
        a.dirty = false
        fadeApply(W.fade, a.v)
        if not W.on and not a.on then bar.Visible = false end
    end
    if not W.on then return end

    W.frames = W.frames + 1
    W.time = W.time + dt
    if now >= W.nextRefresh then
        W.nextRefresh = now + 0.5
        W.refresh(now)
    end

    local s = W.slide
    if s.dirty or W.moved then
        s.dirty = false
        W.moved = false
        bar.Position = UDim2.new(0, W.px, 0, W.py + s.v)
    end
    if State.frame % 2 == 0 then W.edge.Rotation = (now * 50) % 360 end
end

local IND_LINES = 7
local MOVE_NAMES = { "STAND", "RUN", "WALK", "DUCK", "AIR" }

local function indText(parent, order, size, text)
    return new("TextLabel", {
        BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 0, size + 2),
        Font = FONT_BOLD,
        TextSize = size,
        Text = text,
        TextColor3 = C_TEXT,
        TextStrokeColor3 = BLACK,
        TextStrokeTransparency = 0.6,
        LayoutOrder = order,
    }, parent)
end

function Indicators.build(gui)
    local I = Indicators
    local root = new("Frame", {
        Name = "Indicators",
        AnchorPoint = Vector2.new(0.5, 0),
        Position = UDim2.new(0.5, 0, 0.5, 30),
        Size = UDim2.new(0, 200, 0, 138),
        BackgroundTransparency = 1,
        Visible = false,
        ZIndex = 4,
    }, gui)
    new("UIListLayout", {
        FillDirection = Enum.FillDirection.Vertical,
        HorizontalAlignment = Enum.HorizontalAlignment.Center,
        SortOrder = Enum.SortOrder.LayoutOrder,
        Padding = UDim.new(0, 2),
    }, root)

    local track = new("Frame", {
        Name = "Desync", Size = UDim2.new(0, 40, 0, 3), BackgroundColor3 = WHITE,
        BackgroundTransparency = 0.82, BorderSizePixel = 0, LayoutOrder = 1, Visible = HUD.canInv,
    }, root)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, track)
    I.track = track
    I.fill = new("Frame", {
        Size = UDim2.new(0, 0, 1, 0), Position = UDim2.new(0.5, 0, 0, 0),
        BackgroundColor3 = WHITE, BorderSizePixel = 0,
    }, track)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, I.fill)

    I.head = new("TextLabel", {
        Name = "PhobiaLabel", BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 0, 17), Font = FONT_BOLD, TextSize = 15,
        Text = string_upper(NAME), TextColor3 = Theme.accent,
        TextStrokeColor3 = BLACK, TextStrokeTransparency = 0.6,
        LayoutOrder = 0,
    }, root)
    for i = 1, IND_LINES do
        local line = indText(root, 2 + i, 10, "")
        line.Visible = false
        I.lines[i] = line
        I.text[i] = ""
        I.color[i] = -1
        I.shown[i] = false
        I.transitions[i] = { desired = nil, displayed = nil, color = 0, alpha = 0 }
    end
    I.root = root
    I.paint()
end

function Indicators.paint()
    local I = Indicators
    if I.root == nil then return end
    local accent = Theme.accent
    I.palette[0] = C_TEXT
    I.palette[1] = Theme.soft
    I.palette[2] = C_FAIR
    I.palette[3] = C_BAD
    I.palette[4] = C_GOOD

    I.fill.BackgroundColor3 = accent
    if I.head ~= nil then I.head.TextColor3 = accent end
    for i = 1, IND_LINES do I.color[i] = -1 end
end

function Indicators.setLine(i, text, colorId)
    local t = Indicators.transitions[i]
    if t == nil then return end
    t.desired = text
    t.color = colorId or 0
end

function Indicators.stepLines(now)
    local I = Indicators
    local dt = I.lastFrame and clamp(now - I.lastFrame, 0, 0.05) or 0
    I.lastFrame = now
    for i = 1, IND_LINES do
        local t, line = I.transitions[i], I.lines[i]
        if t ~= nil and line ~= nil then
            if t.displayed ~= t.desired then
                t.alpha = math_max(0, t.alpha - dt * 10)
                if t.alpha <= 0 then
                    t.displayed = t.desired
                    if t.displayed ~= nil then line.Text = t.displayed end
                end
            elseif t.displayed ~= nil then
                t.alpha = math_min(1, t.alpha + dt * 8)
            else
                t.alpha = 0
            end
            local visible = t.alpha > 0 or t.displayed ~= nil
            if t.lastVisible ~= visible then
                line.Visible = visible
                t.lastVisible = visible
            end
            if visible then
                -- Write only changed properties; animation timing is unchanged.
                if t.lastAlpha ~= t.alpha then
                    line.TextTransparency = 1 - t.alpha
                    line.TextStrokeTransparency = 1 - 0.4 * t.alpha
                    line.TextSize = 8 + 2 * t.alpha
                    t.lastAlpha = t.alpha
                end
                if I.color[i] ~= t.color then
                    I.color[i] = t.color
                    line.TextColor3 = I.palette[t.color] or C_TEXT
                end
            end
        end
    end
end

function Indicators.render(now)
    local I = Indicators
    local root = I.root
    if root == nil then return end
    local want = cfg.ind == true and State.ready
    if want ~= I.on then
        I.on = want
        root.Visible = want
        I.next = 0
    end
    if not want then I.lastFrame = nil return end
    I.stepLines(now)

    local x = I.x
    if x.dirty then
        x.dirty = false
        root.Position = UDim2.new(0.5, x.v, 0.5, 24)
    end
    local f = I.fillX
    if f.dirty then
        f.dirty = false
        I.fill.Position = UDim2.new(f.v, 0, 0, 0)
    end
    local fw = I.fillW
    if fw.dirty then
        fw.dirty = false
        I.fill.Size = UDim2.new(fw.v, 0, 1, 0)
    end

    if now < I.next then return end
    I.next = now + 0.07

    local scoped = HUD.scoped
    if scoped ~= I.scoped then
        I.scoped = scoped
        Anim.to(I.x, scoped and 46 or 0, 0.25, 3, 0, now)
    end
    -- Desync gauge: the centre is neutral, the bar grows towards the fake side
    -- and its length is the real fake-angle magnitude instead of a fixed half.
    local mag = AA.visMag
    local side = AA.visSide == true
    local frac = 0
    if AA.owned == true and type(mag) == "number" and mag > 0 then
        frac = math_min(mag / 84, 1) * 0.5
        if frac < 0.035 then frac = 0.035 end
    end
    if I.track ~= nil then
        local vis = AA.owned == true or AA.asymOwned == true
        if vis ~= I.trackOn then
            I.trackOn = vis
            I.track.Visible = vis
        end
    end
    if side ~= I.side or frac ~= I.frac then
        I.side = side
        I.frac = frac
        Anim.to(I.fillX, side and 0.5 or (0.5 - frac), 0.18, 3, 0, now)
        Anim.to(I.fillW, frac, 0.18, 3, 0, now)
    end

    local n = 0
    if AA.owned then
        n = n + 1
        local text = "AA " .. (MOVE_NAMES[AA.st] or "?")
        if type(AA.visPitchTag) == "string" then text = text .. " " .. AA.visPitchTag end
        if AA.manual == 1 then
            text = "AA LEFT"
        elseif AA.manual == 2 then
            text = "AA RIGHT"
        end
        I.setLine(n, text, 1)
    end
    local charge = HUD.dt
    if charge > 0 then
        n = n + 1
        I.setLine(n, "DT", charge >= 14 and 1 or 3)
    end
    if AA.lagOwned and AA.lag > 0 then
        n = n + 1
        I.setLine(n, "FL " .. AA.lag, 0)
    end
    local keys = nil
    if Rage.peek then
        keys = "PEEK"
    elseif Rage.force ~= nil and Rage.md ~= nil then
        keys = "DMG " .. Rage.md
    end
    if Rage.fb then keys = keys and (keys .. "  BAIM") or "BAIM" end
    if Rage.fs then keys = keys and (keys .. "  SAFE") or "SAFE" end
    if keys ~= nil then
        n = n + 1
        I.setLine(n, keys, 1)
    end
    if HUD.reload then
        n = n + 1
        I.setLine(n, "RELOAD", 2)
    end
    local ts = Resolver.target
    if ts ~= nil and ts.alive and Resolver.active then
        if cfg.res then
            local text, level = Resolver.describe(ts)
            n = n + 1
            I.setLine(n, text, level == 1 and 4 or (level == 2 and 2 or 0))
        end
        local flags = nil
        if ts.baim then flags = ts.lethal and "LETHAL" or "BAIM" end
        if ts.safe then flags = flags and (flags .. "  SAFE") or "SAFE" end
        if ts.fd then flags = flags and (flags .. "  FD?") or "FD?" end
        if flags ~= nil then
            n = n + 1
            I.setLine(n, flags, 2)
        end
    end
    for i = n + 1, IND_LINES do I.setLine(i, nil, 0) end
end

function Arrows.build(gui)
    local A = Arrows
    local root = new("Frame", {
        Name = "Arrows", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
        Size = UDim2.new(0, 0, 0, 0), BackgroundTransparency = 1, Visible = false, ZIndex = 3,
    }, gui)
    for side = 1, 2 do
        local sx = side == 1 and -1 or 1
        local bars = {}
        for k = 1, 2 do
            local sy = k == 1 and -1 or 1
            bars[k] = new("Frame", {
                AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0, sx * 56, 0, sy * 4),
                Size = UDim2.new(0, 13, 0, 3), Rotation = -sx * sy * 40,
                BackgroundColor3 = WHITE, BackgroundTransparency = 0.78, BorderSizePixel = 0,
            }, root)
            new("UICorner", { CornerRadius = UDim.new(1, 0) }, bars[k])
        end
        A.bars[side] = bars
    end
    A.root = root
end

function Arrows.paint()
    Arrows.state[1] = -1
    Arrows.state[2] = -1
end

function Arrows.render()
    local A = Arrows
    local root = A.root
    if root == nil then return end
    local want = cfg.arrows == true and State.ready and State.alive
    if want ~= A.on then
        A.on = want
        root.Visible = want
    end
    if not want then return end
    local left, right = 0, 0
    local manual = AA.manual
    if manual == 0 and API3.getmanual ~= nil then
        local okM, m = pcall(API3.getmanual)
        if okM and m == "Left" then manual = 1
        elseif okM and m == "Right" then manual = 2 end
    end
    if manual == 1 then
        left = 2
    elseif manual == 2 then
        right = 2
    elseif HUD.inv then
        left = 1
    else
        right = 1
    end
    local state = A.state
    for side = 1, 2 do
        local v = side == 1 and left or right
        if v ~= state[side] then
            state[side] = v
            local color = v == 0 and WHITE or (v == 1 and Theme.accent or Theme.light)
            local alpha = v == 0 and 0.78 or 0
            local bars = A.bars[side]
            for k = 1, 2 do
                bars[k].BackgroundColor3 = color
                bars[k].BackgroundTransparency = alpha
            end
        end
    end
end

function Cross.build(gui)
    local GAP, ARM, THICK, BOX = 12, 12, 2, 60
    local root = new("Frame", {
        Name = "Crosshair", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
        Size = UDim2.new(0, BOX, 0, BOX), BackgroundTransparency = 1, BorderSizePixel = 0,
        Visible = false, ZIndex = 8,
    }, gui)
    local hub = new("Frame", {
        Name = "Hub", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
        Size = UDim2.new(0, BOX, 0, BOX), BackgroundTransparency = 1, BorderSizePixel = 0,
    }, root)
    local function arm2(x, y, w, h)
        local bar = new("Frame", {
            Name = "Arm", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, x, 0.5, y),
            Size = UDim2.new(0, w, 0, h), BackgroundColor3 = WHITE, BorderSizePixel = 0,
        }, hub)
        if bar ~= nil then
            new("UIStroke", {
                ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Color = BLACK, Thickness = 1, Transparency = 0.55,
            }, bar)
        end
        return bar
    end
    arm2(-(GAP + ARM / 2), 0, ARM, THICK)
    arm2(GAP + ARM / 2, 0, ARM, THICK)
    arm2(0, -(GAP + ARM / 2), THICK, ARM)
    arm2(0, GAP + ARM / 2, THICK, ARM)
    arm2(0, 0, THICK, THICK)
    Cross.hub = hub
    Cross.list = Cross.list or {}
    Cross.list[1] = root
    Cross.root = root
end

function Cross.render(now)
    local root = Cross.root
    if root == nil then return end
    local want = cfg.xhair == true and State.ready and State.alive and not HUD.scoped
    if want ~= Cross.on then
        Cross.on = want
        root.Visible = want
    end
    if not want then return end
    local C = Cross
    local px, py = 0.5, 0.5
    local tgt = Resolver.target
    local got = false
    if cfg.xhair_follow ~= false and tgt ~= nil and tgt.alive and tgt.player ~= nil and get_hitbox ~= nil and has(render, "world_to_screen") then
        local part = tgt.part
        local ok, pos = pcall(get_hitbox, tgt.player, part or "head")
        if ok and isVec(pos) then
            local okS, sx, sy, onScreen = pcall(render.world_to_screen, pos)
            if okS and onScreen ~= false and type(sx) == "number" and type(sy) == "number" then
                local w, sh = HUD.size(now)
                if type(w) ~= "number" or w <= 0 then w = 1920 end
                if type(sh) ~= "number" or sh <= 0 then sh = 1080 end
                px, py = sx / w, sy / sh
                got = true
            end
        end
    end
    C.follow = got
    if got then
        C.tx, C.ty = px, py
    else
        C.tx, C.ty = 0.5, 0.5
    end
    local dt = now - (C.spinAt or now)
    if dt < 0 or dt > 0.5 then dt = 0 end
    C.spinAt = now
    C.spin = C.spin + dt * (got and 6 or 26)
    local k = got and 9 or 7
    local f = 1 - math.exp(-k * dt)
    if f < 0 or f > 0.5 then f = 0.2 end
    C.fx = C.fx + (C.tx - C.fx) * f
    C.fy = C.fy + (C.ty - C.fy) * f
    root.Position = UDim2.new(C.fx, 0, C.fy, 0)
    local hub = C.hub
    if hub ~= nil then hub.Rotation = C.spin % 360 end
end

local PANEL_W, PANEL_HEAD, PANEL_ROW = 178, 30, 20

function Panel.new(key, title, rows, spot)
    return {
        title = title, rows = rows, spot = spot, kx = key .. "_x", ky = key .. "_y",
        frame = nil, fade = {}, left = {}, right = {}, lt = {}, rt = {}, n = 0,
        on = false, moved = false, px = nil, py = nil, w = PANEL_W, h = PANEL_HEAD, gx = 0, gy = 0,
        alpha = Anim.new(0), height = Anim.new(PANEL_HEAD), placeAt = 0,
    }
end

function Panel.build(P, gui)
    local fade = P.fade
    local frame = new("Frame", {
        Name = P.title, Size = UDim2.new(0, PANEL_W, 0, PANEL_HEAD), Position = UDim2.new(0, 16, 0, 400),
        BackgroundColor3 = WHITE, BackgroundTransparency = 1, BorderSizePixel = 0,
        ClipsDescendants = true, Visible = false, ZIndex = 6,
    }, gui)
    new("UICorner", { CornerRadius = UDim.new(0, 10) }, frame)
    new("UIGradient", { Rotation = 270, Color = ColorSequence.new(C_BG0, C_BG1) }, frame)
    fadeAdd(fade, frame, "BackgroundTransparency", 0.04)
    local edge = new("UIStroke", {
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Color = C_STROKE, Thickness = 1, Transparency = 1,
    }, frame)
    fadeAdd(fade, edge, "Transparency", 0)

    P.dot = new("Frame", {
        Name = "Dot", Position = UDim2.new(0, 12, 0, 12), Size = UDim2.new(0, 6, 0, 6),
        BackgroundColor3 = Theme.accent, BackgroundTransparency = 1, BorderSizePixel = 0,
    }, frame)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, P.dot)
    fadeAdd(fade, P.dot, "BackgroundTransparency", 0)
    local title = new("TextLabel", {
        Name = "Title", Position = UDim2.new(0, 26, 0, 0), Size = UDim2.new(1, -38, 0, PANEL_HEAD),
        BackgroundTransparency = 1, Font = FONT_MEDIUM, TextSize = 13, Text = P.title, TextColor3 = C_TEXT,
        TextTransparency = 1, TextXAlignment = Enum.TextXAlignment.Left,
    }, frame)
    fadeAdd(fade, title, "TextTransparency", 0)
    local rule = new("Frame", {
        Name = "Rule", Position = UDim2.new(0, 10, 0, PANEL_HEAD), Size = UDim2.new(1, -20, 0, 1),
        BackgroundColor3 = C_STROKE, BackgroundTransparency = 1, BorderSizePixel = 0,
    }, frame)
    fadeAdd(fade, rule, "BackgroundTransparency", 0.15)

    for i = 1, P.rows do
        local y = PANEL_HEAD + 6 + (i - 1) * PANEL_ROW
        local left = new("TextLabel", {
            Name = "Key" .. i, Position = UDim2.new(0, 12, 0, y), Size = UDim2.new(1, -24, 0, PANEL_ROW - 2),
            BackgroundTransparency = 1, Font = FONT_MEDIUM, TextSize = 12, Text = "", TextColor3 = C_MUTED,
            TextTransparency = 1, TextXAlignment = Enum.TextXAlignment.Left, Visible = false,
        }, frame)
        local right = new("TextLabel", {
            Name = "Value" .. i, Position = UDim2.new(0, 12, 0, y), Size = UDim2.new(1, -24, 0, PANEL_ROW - 2),
            BackgroundTransparency = 1, Font = FONT_MEDIUM, TextSize = 12, Text = "", TextColor3 = C_TEXT,
            TextTransparency = 1, TextXAlignment = Enum.TextXAlignment.Right, Visible = false,
        }, frame)
        fadeAdd(fade, left, "TextTransparency", 0)
        fadeAdd(fade, right, "TextTransparency", 0)
        P.left[i] = left
        P.right[i] = right
        P.lt[i] = ""
        P.rt[i] = ""
    end
    P.frame = frame
    Drag.list[#Drag.list + 1] = P
end

function Panel.paint(P)
    if P.frame ~= nil then P.dot.BackgroundColor3 = Theme.accent end
end

function Panel.row(P, i, left, right)
    if left ~= P.lt[i] then
        P.lt[i] = left
        P.left[i].Text = left
    end
    if right ~= P.rt[i] then
        P.rt[i] = right
        P.right[i].Text = right
    end
end

function Panel.count(P, n, now)
    if n == P.n then return end
    for i = 1, P.rows do
        local vis = i <= n
        if vis ~= (i <= P.n) then
            P.left[i].Visible = vis
            P.right[i].Visible = vis
        end
    end
    P.n = n
    local target = PANEL_HEAD
    if n > 0 then target = PANEL_HEAD + 6 + n * PANEL_ROW + 6 end
    Anim.to(P.height, target, 0.22, 3, 0, now)
end

function Panel.render(P, now, want)
    local frame = P.frame
    if frame == nil then return end
    if want ~= P.on then
        P.on = want
        if want then
            frame.Visible = true
            P.placeAt = 0
            Anim.to(P.alpha, 1, 0.3, 2, 0, now)
        else
            Anim.to(P.alpha, 0, 0.2, 2, 0, now)
        end
    end
    local a = P.alpha
    if a.dirty then
        a.dirty = false
        fadeApply(P.fade, a.v)
        if not P.on and not a.on then frame.Visible = false end
    end
    if not P.on then return end
    local h = P.height
    if h.dirty then
        h.dirty = false
        P.h = h.v
        frame.Size = UDim2.new(0, PANEL_W, 0, h.v)
    end
    if now >= P.placeAt then
        P.placeAt = now + 1
        if Drag.active ~= P then Drag.place(P, now) end
    end
    if P.moved then
        P.moved = false
        frame.Position = UDim2.new(0, P.px, 0, P.py)
    end
end

local CHEAT_REFS = {
    { "Double tap", "RAGE", "Aimbot", "Double tap" },
    { "Hide shots", "AA", "Other", "On shot anti-aim" },
    { "Fake duck", "RAGE", "Other", "Duck peek assist" },
    { "Freestanding", "AA", "Anti-aimbot angles", "Freestanding" },
    { "Edge yaw", "AA", "Anti-aimbot angles", "Edge yaw" },
    { "Slow motion", "AA", "Other", "Slow motion" },
}

function BindFallback.init()
    local function add(key, names)
        local refs = {}
        for i = 1, #names do
            for j = 1, #CHEAT_REFS do
                if CHEAT_REFS[j][1] == names[i] then refs[#refs + 1] = CHEAT_REFS[j] end
            end
        end
        CHEAT_KEYS[key] = refs
    end
    add("peek_key", { "Double tap" })
    add("fbaim", { "Force body aim" })
    add("fsafe", { "Force safe point" })
end

function BindFallback.read(key)
    local B = rawget(_G, "Bind")
    if type(B) == "table" and B[key] == true then return true end
    local refs = CHEAT_KEYS[key]
    if refs == nil or not has(ui, "reference") or not has(ui, "get") then return false end
    for i = 1, #refs do
        local r = refs[i]
        local ok, a, b = pcall(ui.reference, r[2], r[3], r[4])
        if ok then
            if a ~= nil then
                local ok2, v = pcall(ui.get, a)
                if ok2 and v == true then return true end
            end
            if b ~= nil then
                local ok3, v2 = pcall(ui.get, b)
                if ok3 and v2 == true then return true end
            end
        end
    end
    return false
end

local function loadCheatBinds()
    local list = {}
    if has(ui, "reference") and has(ui, "get") then
        for i = 1, #CHEAT_REFS do
            local r = CHEAT_REFS[i]
            local ok, a, b = pcall(ui.reference, r[2], r[3], r[4])
            if ok and a ~= nil then
                if b ~= nil then a = b end
                list[#list + 1] = { r[1], a }
            end
        end
    end
    return list
end

BindFallback.init()

Binds.panel = Panel.new("kb", "Keybinds", 12, function()
    local _, sh = HUD.size(0)
    return 16, math_floor(sh * 0.4)
end)

function Binds.render(now)
    local B = Binds
    local P = B.panel
    if P.frame == nil then return end
    local want = cfg.kb == true and State.ready
    if want and now >= B.next then
        B.next = now + 0.12
        local n = 0
        if Rage.peek then
            n = n + 1
            Panel.row(P, n, "Double tap peek", "held")
        end
        if Rage.force ~= nil and not Rage.peek then
            n = n + 1
            Panel.row(P, n, "Damage override", tostring(Rage.force))
        end
        if Bind.fbaim then
            n = n + 1
            Panel.row(P, n, "Force body aim", "on")
        end
        if Bind.fsafe then
            n = n + 1
            Panel.row(P, n, "Force safe point", "on")
        end
        if Bind.aa_invert then
            n = n + 1
            Panel.row(P, n, "Invert side", "on")
        end
        if AA.manual ~= 0 then
            n = n + 1
            Panel.row(P, n, "Manual yaw", AA.manual == 1 and "left" or "right")
        end
        if cfg.kb_cheat then
            local cheat = B.cheat
            if cheat == nil then
                cheat = loadCheatBinds()
                B.cheat = cheat
            end
            local fresh = now >= B.cheatAt
            if fresh then B.cheatAt = now + 0.25 end
            local state = B.cheatOn
            for i = 1, #cheat do
                if fresh then
                    local ok, v = pcall(ui.get, cheat[i][2])
                    state[i] = ok and v == true
                end
                if state[i] and n < 12 then
                    n = n + 1
                    Panel.row(P, n, cheat[i][1], "on")
                end
            end
        end
        B.n = n
        Panel.count(P, n, now)
    end
    Panel.render(P, now, want and (B.n > 0 or HUD.menuOpen))
end

Board.tail = Panel.new("rs", "Resolver trace", 6, function()
    local _, sh = HUD.size(0)
    return 196, math_floor(sh * 0.68)
end)

function Board.renderTrace(now)
    local P = Board.tail
    if P.frame == nil then return end
    local want = cfg.res == true and State.ready
    if want and now >= (Board.tailNext or 0) then
        Board.tailNext = now + 0.2
        local log = Resolver.log
        local n = Resolver.logN or 0
        for i = 1, 6 do
            local text = nil
            if log ~= nil and n > 0 then
                local idx = ((Resolver.logI or 1) - (6 - i) - 1) % 24 + 1
                local v = log[idx]
                if v ~= nil then text = v end
            end
            Panel.row(P, i, "", text or "")
        end
        Panel.count(P, 6, now)
    end
    Panel.render(P, now, want)
end

Board.panel = Panel.new("st", "Statistics panel", 7, function()
    local _, sh = HUD.size(0)
    return 16, math_floor(sh * 0.4) + 152
end)

function Board.render(now)
    Board.renderTrace(now)
    local B = Board
    local P = B.panel
    if P.frame == nil then return end
    local want = cfg.stats == true and State.ready
    if want and Stats.dirty and now >= B.next then
        B.next = now + 0.25
        Stats.dirty = false
        local done = Stats.hits + Stats.miss
        local rate = "0%"
        if done > 0 then rate = math_floor(Stats.hits / done * 100 + 0.5) .. "%" end
        Panel.row(P, 1, "Shots", tostring(Stats.shots))
        Panel.row(P, 2, "Hit rate", rate)
        Panel.row(P, 3, "Headshots", tostring(Stats.head))
        Panel.row(P, 4, "Kills", tostring(Stats.kills))
        Panel.row(P, 5, "Resolver misses", tostring(Stats.rmiss))
        Panel.row(P, 6, "Damage dealt", tostring(math_floor(Stats.dealt + 0.5)))
        Panel.row(P, 7, "Damage taken", tostring(math_floor(Stats.taken + 0.5)))
        Panel.count(P, 7, now)
    end
    Panel.render(P, now, want)
end

local TOAST_H, TOAST_GAP, TOAST_LIFE, TOAST_SLOTS = 24, 6, 3, 6
local TOAST_W = 326
local TOAST_CHARS = 44
local TOAST_MAX = 4

function Logs.build(gui)
    local L = Logs
    local _, sh = viewport()
    local rows = TOAST_MAX * (TOAST_H + TOAST_GAP)
    local root = new("Frame", {
        Name = "Logs", AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0.5, math_floor(sh * 0.17 + 0.5)),
        Size = UDim2.new(0, TOAST_W, 0, rows), BackgroundTransparency = 1, ZIndex = 5,
    }, gui)
    for i = 1, TOAST_SLOTS do
        local frame = new("Frame", {
            Name = "Toast", AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 0),
            Size = UDim2.new(0, TOAST_W, 0, TOAST_H),
            BackgroundColor3 = C_BG1, BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false,
        }, root)
        new("UICorner", { CornerRadius = UDim.new(0, 8) }, frame)
        local stroke = new("UIStroke", {
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Color = C_STROKE, Thickness = 1, Transparency = 1,
        }, frame)
        new("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 12) }, frame)
        row(frame, 7)
        local dot = new("Frame", {
            Name = "Dot", Size = UDim2.new(0, 6, 0, 6), BackgroundColor3 = WHITE,
            BackgroundTransparency = 1, BorderSizePixel = 0, LayoutOrder = 1,
        }, frame)
        new("UICorner", { CornerRadius = UDim.new(1, 0) }, dot)
        local label = new("TextLabel", {
            BackgroundTransparency = 1, Size = UDim2.new(1, -18, 1, 0),
            Font = FONT_MEDIUM, TextSize = 12, Text = "", TextColor3 = C_MUTED,
            TextTransparency = 1, TextWrapped = false, LayoutOrder = 2,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, frame)
        if label ~= nil then
            pcall(function() label.TextTruncate = Enum.TextTruncate.AtEnd end)
        end
        L.pool[i] = { frame = frame, stroke = stroke, dot = dot, label = label, alpha = Anim.new(0), y = Anim.new(0), born = 0, state = 0 }
    end
    L.root = root
end

local function logsLayout(now)
    local list = Logs.list
    for i = 1, #list do
        local t = list[i]
        local target = (i - 1) * (TOAST_H + TOAST_GAP)
        if t.slotY ~= target then
            t.slotY = target
            Anim.to(t.y, target, 0.28, 3, 0, now)
        end
    end
end

function Logs.dismiss(t, now)
    local list = Logs.list
    for i = 1, #list do
        if list[i] == t then
            table_remove(list, i)
            break
        end
    end
    t.state = 2
    t.slotY = nil
    Anim.to(t.alpha, 0, 0.25, 2, 0, now)
    Anim.to(t.y, t.y.v - 8, 0.25, 2, 0, now)
    logsLayout(now)
end

function Logs.push(text, color, now)
    local L = Logs
    if L.root == nil then return end
    local list = L.list
    if L.lastText == text and L.lastAt ~= nil and now - L.lastAt < 1.2 then return end
    L.lastText = text
    L.lastAt = now
    if #list >= TOAST_MAX then Logs.dismiss(list[1], now) end
    local t = nil
    for i = 1, TOAST_SLOTS do
        if L.pool[i].state == 0 then
            t = L.pool[i]
            break
        end
    end
    if t == nil then
        for i = 1, TOAST_SLOTS do
            if L.pool[i].state == 2 then
                t = L.pool[i]
                break
            end
        end
    end
    if t == nil then return end
    t.state = 1
    t.born = now
    if #text > TOAST_CHARS then text = string_sub(text, 1, TOAST_CHARS - 3) .. "..." end
    t.label.Text = text
    t.label.TextColor3 = color
    t.dot.BackgroundColor3 = color
    t.frame.Visible = true
    list[#list + 1] = t
    local target = (#list - 1) * (TOAST_H + TOAST_GAP)
    t.slotY = target
    Anim.set(t.y, target + 12)
    Anim.to(t.y, target, 0.32, 3, 0, now)
    Anim.set(t.alpha, 0)
    Anim.to(t.alpha, 1, 0.22, 2, 0, now)
    L.busy = L.busy + 1
end

function Logs.render(now)
    local L = Logs
    if L.busy <= 0 then return end
    local busy = 0
    local pool = L.pool
    for i = 1, TOAST_SLOTS do
        local t = pool[i]
        local state = t.state
        if state ~= 0 then
            busy = busy + 1
            if state == 1 and now - t.born >= TOAST_LIFE then
                Logs.dismiss(t, now)
                state = 2
            end
            local a = t.alpha
            if a.dirty then
                a.dirty = false
                local v = a.v
                t.frame.BackgroundTransparency = 1 - 0.9 * v
                t.stroke.Transparency = 1 - 0.8 * v
                t.dot.BackgroundTransparency = 1 - v
                t.label.TextTransparency = 1 - v
                if state == 2 and not a.on then
                    t.state = 0
                    t.frame.Visible = false
                    busy = busy - 1
                end
            end
            local y = t.y
            if y.dirty then
                y.dirty = false
                t.frame.Position = UDim2.new(0.5, 0, 0, y.v)
            end
        end
    end
    L.busy = busy
end

function Logs.clear()
    local L = Logs
    for i = 1, TOAST_SLOTS do
        local t = L.pool[i]
        if t ~= nil and t.state ~= 0 then
            t.state = 0
            t.frame.Visible = false
        end
    end
    L.list = {}
    L.busy = 0
end

function DmgNum.build(gui)
    local D = DmgNum
    local root = new("Frame", {
        Name = "DamageNumbers", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
        Size = UDim2.new(0, 0, 0, 0), BackgroundTransparency = 1, ZIndex = 4,
    }, gui)
    for i = 1, 5 do
        local text = new("TextLabel", {
            AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 30, 0, 0), Size = UDim2.new(0, 70, 0, 18),
            BackgroundTransparency = 1, Font = FONT_BOLD, TextSize = 15, Text = "", TextColor3 = WHITE,
            TextTransparency = 1, TextStrokeColor3 = BLACK, TextStrokeTransparency = 1,
            TextXAlignment = Enum.TextXAlignment.Left, Visible = false,
        }, root)
        D.pool[i] = { label = text, on = false, t0 = 0, x = 30, y = 0, rise = -1, step = -1 }
    end
    D.root = root
end

function DmgNum.spawn(damage, head, killed, now)
    local D = DmgNum
    if D.root == nil or not cfg.dmgnum or not State.ready then return end
    if type(damage) ~= "number" or damage <= 0 then return end
    local c = nil
    for i = 1, 5 do
        if not D.pool[i].on then c = i break end
    end
    if c == nil then c = D.cursor % 5 + 1 end
    D.cursor = c
    local m = D.pool[c]
    if not m.on then D.busy = D.busy + 1 end
    m.on = true
    m.t0 = now
    m.x = 30 + math_random(0, 22)
    m.y = -6 - math_random(0, 16)
    m.rise = -1
    m.step = -1
    m.label.Text = "-" .. math_floor(damage + 0.5)
    m.label.TextTransparency = 0
    m.label.TextStrokeTransparency = 0.35
    m.label.TextColor3 = killed and C_GOOD or (head and Theme.light or WHITE)
    m.label.Visible = true
end

function DmgNum.render(now)
    local D = DmgNum
    if D.busy <= 0 then return end
    local busy = 0
    for i = 1, 5 do
        local m = D.pool[i]
        if m.on then
            local age = now - m.t0
            if age >= 0.9 or not cfg.dmgnum then
                m.on = false
                m.label.Visible = false
            else
                busy = busy + 1
                local u = 1 - age / 0.9
                local rise = math_floor((1 - u * u * u) * 30 + 0.5)
                if rise ~= m.rise then
                    m.rise = rise
                    m.label.Position = UDim2.new(0, m.x, 0, m.y - rise)
                end
                local alpha = 1
                if age > 0.55 then alpha = 1 - (age - 0.55) / 0.35 end
                if alpha < 0 then alpha = 0 end
                local step = math_floor(alpha * 12 + 0.5)
                if step ~= m.step then
                    m.step = step
                    m.label.TextTransparency = 1 - step / 12
                    m.label.TextStrokeTransparency = 1 - step / 24
                end
            end
        end
    end
    D.busy = busy
end

local TH_W, TH_H = 248, 70

local function thudSpot()
    local sw, sh = HUD.size(0)
    return math_floor(sw * 0.5 - TH_W * 0.5), math_floor(sh - 190)
end

function TargetHud.build(gui)
    local T = TargetHud
    local fade = T.fade
    local card = new("Frame", {
        Name = "TargetHud", Size = UDim2.new(0, TH_W, 0, TH_H), Position = UDim2.new(0, 400, 0, 600),
        BackgroundColor3 = WHITE, BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false, ZIndex = 6,
    }, gui)
    new("UICorner", { CornerRadius = UDim.new(0, 12) }, card)
    new("UIGradient", { Rotation = 270, Color = ColorSequence.new(C_BG0, C_BG1) }, card)
    fadeAdd(fade, card, "BackgroundTransparency", 0.04)
    local edge = new("UIStroke", {
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Color = C_STROKE, Thickness = 1, Transparency = 1,
    }, card)
    fadeAdd(fade, edge, "Transparency", 0)

    local holder = new("Frame", {
        Name = "Avatar", Position = UDim2.new(0, 10, 0, 10), Size = UDim2.new(0, 50, 0, 50),
        BackgroundColor3 = Theme.deep, BackgroundTransparency = 1, BorderSizePixel = 0,
    }, card)
    new("UICorner", { CornerRadius = UDim.new(0, 10) }, holder)
    fadeAdd(fade, holder, "BackgroundTransparency", 0)
    T.holder = holder
    T.letter = new("TextLabel", {
        Name = "Letter", Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, Font = FONT_BLACK, TextSize = 22,
        Text = "", TextColor3 = WHITE, TextTransparency = 1,
    }, holder)
    fadeAdd(fade, T.letter, "TextTransparency", 0)
    T.image = new("ImageLabel", {
        Name = "Portrait", Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, Image = "", ImageTransparency = 1,
    }, holder)
    new("UICorner", { CornerRadius = UDim.new(0, 10) }, T.image)
    fadeAdd(fade, T.image, "ImageTransparency", 0)

    T.name = new("TextLabel", {
        Name = "Title", Position = UDim2.new(0, 70, 0, 9), Size = UDim2.new(1, -136, 0, 18), BackgroundTransparency = 1,
        Font = FONT_BOLD, TextSize = 14, Text = "", TextColor3 = C_TEXT, TextTransparency = 1,
        TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
    }, card)
    fadeAdd(fade, T.name, "TextTransparency", 0)
    T.hp = new("TextLabel", {
        Name = "Health", AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -12, 0, 9), Size = UDim2.new(0, 60, 0, 18),
        BackgroundTransparency = 1, Font = FONT_MEDIUM, TextSize = 12, Text = "", TextColor3 = C_MUTED, TextTransparency = 1,
        TextXAlignment = Enum.TextXAlignment.Right,
    }, card)
    fadeAdd(fade, T.hp, "TextTransparency", 0)
    T.sub = new("TextLabel", {
        Name = "Info", Position = UDim2.new(0, 70, 0, 28), Size = UDim2.new(1, -82, 0, 14), BackgroundTransparency = 1,
        Font = FONT_MEDIUM, TextSize = 11, Text = "", TextColor3 = C_MUTED, TextTransparency = 1,
        TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
    }, card)
    fadeAdd(fade, T.sub, "TextTransparency", 0)

    local back = new("Frame", {
        Name = "Bar", Position = UDim2.new(0, 70, 0, 49), Size = UDim2.new(1, -82, 0, 8),
        BackgroundColor3 = BLACK, BackgroundTransparency = 1, BorderSizePixel = 0,
    }, card)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, back)
    fadeAdd(fade, back, "BackgroundTransparency", 0.55)
    T.fill = new("Frame", {
        Name = "Fill", Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = WHITE, BackgroundTransparency = 1, BorderSizePixel = 0,
    }, back)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, T.fill)
    fadeAdd(fade, T.fill, "BackgroundTransparency", 0)
    T.shine = new("UIGradient", {}, T.fill)

    T.card = card
    T.spot = thudSpot
    Drag.list[#Drag.list + 1] = T
    T.paint()
end

function TargetHud.paint()
    local T = TargetHud
    if T.card == nil then return end
    T.holder.BackgroundColor3 = Theme.deep
    T.rate = 0
end

local function portrait(s)
    local key = s.key
    if type(key) == "number" and key > 0 and key == math_floor(key) then
        return "rbxthumb://type=AvatarHeadShot&id=" .. string_format("%d", key) .. "&w=150&h=150"
    end
    return ""
end

local function thudTexts(T, s, now)
    T.next = now + 0.1
    local name, sub, hpText, frac, rate
    if s == nil then
        name, sub, hpText, frac, rate = "No target", "waiting for the ragebot", "", 0, 1
    else
        name = s.name
        if type(name) ~= "string" then name = "?" end
        local hp = clamp(math_floor(s.hp + 0.5), 0, 100)
        if not s.alive then hp = 0 end
        hpText = hp .. " hp"
        frac = hp / 100
        rate = hp > 60 and 1 or (hp > 30 and 2 or 3)
        if not s.alive then
            sub = "dead"
        elseif cfg.res and Resolver.active then
            sub = Resolver.describe(s)
            if s.baim then sub = sub .. (s.lethal and "  |  lethal" or "  |  baim") end
            if s.misses > 0 then sub = sub .. "  |  " .. s.misses .. (s.misses == 1 and " miss" or " misses") end
        else
            sub = type(s.wep) == "string" and s.wep or ""
        end
    end
    if name ~= T.tName then
        T.tName = name
        T.name.Text = name
        T.letter.Text = string.upper(string_sub(name, 1, 1))
    end
    local img = s ~= nil and portrait(s) or ""
    if img ~= T.tImg then
        T.tImg = img
        T.image.Image = img
    end
    if sub ~= T.tSub then
        T.tSub = sub
        T.sub.Text = sub
    end
    if hpText ~= T.tHp then
        T.tHp = hpText
        T.hp.Text = hpText
    end
    if frac ~= T.frac then
        T.frac = frac
        Anim.to(T.bar, frac, 0.28, 3, 0, now)
    end
    if rate ~= T.rate then
        T.rate = rate
        local c = rate == 1 and Theme.accent or (rate == 2 and C_FAIR or C_BAD)
        T.shine.Color = colorSeq3(c, mix(c, WHITE, 0.45), c)
    end
end

function TargetHud.render(now)
    local T = TargetHud
    local card = T.card
    if card == nil then return end
    local enabled = cfg.thud == true and State.ready
    local s = nil
    if enabled then
        local ts = Resolver.target
        if ts ~= nil and ts.alive then
            T.s = ts
            T.lostAt = now
        elseif T.s ~= nil and now - T.lostAt > 1.2 then
            T.s = nil
        end
        s = T.s
    else
        T.s = nil
    end
    local want = s ~= nil or (enabled and HUD.menuOpen)
    if want ~= T.on then
        T.on = want
        if want then
            card.Visible = true
            T.next = 0
            T.placeAt = 0
            Anim.set(T.slide, 14)
            Anim.to(T.slide, 0, 0.4, 3, 0, now)
            Anim.to(T.alpha, 1, 0.3, 2, 0, now)
        else
            Anim.to(T.alpha, 0, 0.22, 2, 0, now)
            Anim.to(T.slide, 10, 0.22, 2, 0, now)
        end
    end
    local a = T.alpha
    if a.dirty then
        a.dirty = false
        fadeApply(T.fade, a.v)
        if not T.on and not a.on then card.Visible = false end
    end
    if not T.on then return end

    if now >= T.next then thudTexts(T, s, now) end
    local b = T.bar
    if b.dirty then
        b.dirty = false
        T.fill.Size = UDim2.new(b.v, 0, 1, 0)
    end
    if now >= T.placeAt then
        T.placeAt = now + 1
        if Drag.active ~= T then Drag.place(T, now) end
    end
    local sl = T.slide
    if sl.dirty or T.moved then
        sl.dirty = false
        T.moved = false
        card.Position = UDim2.new(0, T.px, 0, T.py + sl.v)
    end
    if now >= (T.shineAt or 0) then
        T.shineAt = now + 0.1
        T.shine.Offset = Vector2.new((now * 0.6) % 2 - 1, 0)
    end
end

local ISLAND_H = 38

function Island.build(gui)
    local I = Island
    local root = new("Frame", {
        Name = "Island", AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 340),
        Size = UDim2.new(0, 0, 0, ISLAND_H), BackgroundColor3 = C_BG0, BackgroundTransparency = 0.06,
        BorderSizePixel = 0, ClipsDescendants = true, Visible = false, ZIndex = 8,
    }, gui)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, root)
    new("UIStroke", { ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Color = C_STROKE, Thickness = 1, Transparency = 0.1 }, root)
    I.dot = new("Frame", {
        Name = "Dot", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0, 19, 0.5, 0), Size = UDim2.new(0, 4, 0, 4),
        BackgroundColor3 = Theme.accent, BorderSizePixel = 0,
    }, root)
    new("UICorner", { CornerRadius = UDim.new(1, 0) }, I.dot)
    I.glow = new("UIStroke", { ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Color = Theme.accent, Thickness = 3, Transparency = 0.65 }, I.dot)
    I.text = new("TextLabel", {
        Name = "Text", Position = UDim2.new(0, 38, 0, 0), Size = UDim2.new(0, 480, 1, 0), BackgroundTransparency = 1,
        Font = FONT_MEDIUM, TextSize = 13, Text = "", TextColor3 = C_TEXT, TextTransparency = 1,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, root)
    I.root = root
end

function Island.push(text, kind)
    local I = Island
    if I.root == nil or not cfg.island then return end
    local q = I.queue
    local n = #q
    if n > 0 and q[n][1] == text then return end
    if I.cur ~= nil and I.cur[1] == text and I.state == 1 then return end
    if n >= 4 then table_remove(q, 1) end
    q[#q + 1] = { text, kind or 1 }
end

function Island.render(now)
    local I = Island
    local root = I.root
    if root == nil then return end
    local state = I.state
    if state == 0 then
        local q = I.queue
        if #q > 0 and State.ready and cfg.island then
            local item = table_remove(q, 1)
            I.cur = item
            I.state = 1
            I.t0 = now
            local kind = item[2]
            local c = kind == 2 and C_GOOD or (kind == 3 and C_FAIR or (kind == 4 and C_BAD or Theme.accent))
            I.dot.BackgroundColor3 = c
            I.glow.Color = c
            I.text.Text = item[1]
            local w = clamp(measure(item[1], 13, FONT_MEDIUM) + 58, 150, 520)
            root.Visible = true
            I.top = HUD.guiInset() + 8
            Anim.set(I.aW, 0)
            Anim.set(I.aY, I.top - 10)
            Anim.set(I.aText, 0)
            Anim.set(I.aDot, 4)
            Anim.to(I.aW, w, 0.55, 3, 0, now)
            Anim.to(I.aY, I.top, 0.55, 3, 0, now)
            Anim.to(I.aText, 1, 0.35, 3, 0.14, now)
            Anim.to(I.aDot, 9, 0.45, 5, 0.1, now)
        elseif #q > 0 and not cfg.island then
            I.queue = {}
        end
    elseif state == 1 then
        local hold = #I.queue > 0 and 1.7 or 2.9
        if now - I.t0 >= hold then
            I.state = 2
            Anim.to(I.aText, 0, 0.2, 2, 0, now)
            Anim.to(I.aDot, 4, 0.22, 2, 0, now)
            Anim.to(I.aW, 0, 0.42, 9, 0.08, now)
            Anim.to(I.aY, I.top - 10, 0.42, 9, 0.08, now)
        end
    elseif not I.aW.on then
        I.state = 0
        I.cur = nil
        I.aW.dirty = false
        I.aY.dirty = false
        root.Size = UDim2.new(0, 0, 0, ISLAND_H)
        root.Visible = false
    end
    if I.state == 0 then return end

    local w, y = I.aW, I.aY
    if w.dirty or y.dirty then
        w.dirty = false
        y.dirty = false
        root.Size = UDim2.new(0, w.v, 0, ISLAND_H)
        root.Position = UDim2.new(0.5, 0, 0, y.v)
    end
    local t = I.aText
    if t.dirty then
        t.dirty = false
        I.text.TextTransparency = 1 - t.v
        I.text.Position = UDim2.new(0, 38 + (1 - t.v) * 8, 0, 0)
    end
    local d = I.aDot
    if d.dirty then
        d.dirty = false
        I.dot.Size = UDim2.new(0, d.v, 0, d.v)
    end
end

function Screen.build(gui)
    local S = Screen
    local root = new("Frame", {
        Name = "Vignette", Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, Visible = false, ZIndex = 1,
    }, gui)
    for k = 1, 4 do
        local horizontal = k <= 2
        local edge = new("Frame", {
            AnchorPoint = Vector2.new(k == 4 and 1 or 0, k == 2 and 1 or 0),
            Position = UDim2.new(k == 4 and 1 or 0, 0, k == 2 and 1 or 0, 0),
            Size = horizontal and UDim2.new(1, 0, 0.24, 0) or UDim2.new(0.16, 0, 1, 0),
            BackgroundColor3 = C_BAD, BackgroundTransparency = 1, BorderSizePixel = 0,
        }, root)
        new("UIGradient", {
            Rotation = k == 1 and 90 or (k == 2 and 270 or (k == 3 and 0 or 180)),
            Transparency = NumberSequence.new(0.35, 1),
        }, edge)
        S.edges[k] = edge
    end
    S.root = root
end

function Screen.render(now)
    local S = Screen
    local root = S.root
    if root == nil then return end
    local low = cfg.lowhp == true and State.ready and State.alive and Me.known and State.hp > 0 and State.hp <= 30
    if low ~= S.vigOn then
        S.vigOn = low
        if low then root.Visible = true end
        Anim.to(S.aVig, low and 1 or 0, low and 0.35 or 0.6, 2, 0, now)
    end
    local v = S.aVig
    if v.dirty or (S.vigOn and State.frame % 2 == 0) then
        v.dirty = false
        local k = v.v * (0.72 + 0.28 * math_sin(now * 4.2))
        local t = 1 - k
        local edges = S.edges
        for i = 1, 4 do edges[i].BackgroundTransparency = t end
        if not S.vigOn and not v.on then root.Visible = false end
    end
end

function Screen.cleanup()
end

function Intro.build()
    local T = Intro
    local _, sh = viewport()
    local scale = clamp(sh / 900, 0.6, 2.4)
    local F = math_floor(100 * scale + 0.5)
    if F < 40 then F = 40 end
    local first, rest = string_sub(NAME, 1, 1), string_sub(NAME, 2)
    local H = math_ceil(F * 1.26)
    T.fs = F

    local gui = new("ScreenGui", {
        Name = "PhobiaIntro", ResetOnSpawn = false, IgnoreGuiInset = true,
        DisplayOrder = 10000, ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    })
    if gui == nil then return end
    T.gui = gui
    mount(gui)

    T.dim = new("Frame", {
        Name = "Dim", Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = Color3.fromRGB(9, 9, 14),
        BackgroundTransparency = 1, BorderSizePixel = 0,
    }, gui)

    local mask = new("Frame", {
        Name = "Mask", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
        Size = UDim2.new(0, 40, 0, H), BackgroundTransparency = 1, ClipsDescendants = true,
    }, gui)
    T.lift = new("Frame", {
        Name = "Lift", Position = UDim2.new(0, 0, 1, 0), Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1,
    }, mask)
    local word = new("Frame", {
        Name = "Word", Position = UDim2.new(0.5, 0, 0, 0), Size = UDim2.new(0, 40, 1, 0),
        BackgroundTransparency = 1, ClipsDescendants = false,
    }, T.lift)
    local head = new("TextLabel", {
        Name = "First", Position = UDim2.new(0, 0, 0, 0), Size = UDim2.new(0, F, 1, 0),
        BackgroundTransparency = 1, Font = FONT_BLACK, TextSize = F,
        Text = first, TextColor3 = Theme.accent, TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
    }, word)
    local slot = new("Frame", {
        Name = "Slot", Position = UDim2.new(0, F, 0, 0), Size = UDim2.new(0, 0, 1, 0),
        BackgroundTransparency = 1, ClipsDescendants = true,
    }, word)
    local tail = new("TextLabel", {
        Name = "Rest", Position = UDim2.new(0, 0, 0, 0), Size = UDim2.new(0, F * 4, 1, 0),
        BackgroundTransparency = 1, Font = FONT_BLACK, TextSize = F,
        Text = rest, TextColor3 = C_TEXT, TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
    }, slot)

    if T.lift == nil or word == nil or slot == nil or head == nil or tail == nil then
        T.gui = nil
        pcall(function() gui:Destroy() end)
        return
    end

    local function advance(label, text, fallback)
        local w = nil
        local ok = pcall(function()
            label.Text = text
            w = label.TextBounds.X
        end)
        if ok and type(w) == "number" and w > 1 and w == w then return math_ceil(w + 1) end
        local m = nil
        ok = pcall(function() m = measure(text, F, FONT_BLACK) end)
        if ok and type(m) == "number" and m > 1 then return math_ceil(m + 1) end
        return fallback
    end
    local wP = advance(head, first, math_ceil(F * 0.62))
    local wR = advance(tail, rest, math_ceil(F * 0.62 * #rest))
    local W = wP + wR

    pcall(function()
        head.Size = UDim2.new(0, wP, 1, 0)
        slot.Position = UDim2.new(0, wP, 0, 0)
        slot.Size = UDim2.new(0, 0, 1, 0)
        tail.Size = UDim2.new(0, wR + 4, 1, 0)
        word.Size = UDim2.new(0, W + 4, 1, 0)
        mask.Size = UDim2.new(0, W + 8, 0, H)
    end)

    T.word = word
    T.slot = slot
    T.x0 = -wP / 2
    T.x1 = -W / 2
    T.slotW = wR
end

function Intro.cleanup()
    local T = Intro
    T.active = false
    if T.gui ~= nil then
        pcall(function() T.gui:Destroy() end)
        T.gui = nil
    end
    T.dim, T.mask, T.lift, T.word, T.head, T.rest = nil, nil, nil, nil, nil, nil
end

function Intro.finish()
    Intro.cleanup()
    if not State.ready then
        State.ready = true
        if cfg.island and Island.root ~= nil then
            Island.push(NAME .. " " .. VERSION .. " loaded", 1)
        elseif type(notify) == "function" then
            pcall(notify, NAME, "Loaded, " .. VERSION, 3, false)
        end
    end
end

function Intro.start()
    local ok, err = pcall(Intro.build)
    if not ok then
        report("intro", err)
        Intro.finish()
        return
    end
    local T = Intro
    if T.gui == nil or T.slot == nil or T.word == nil then
        Intro.finish()
        return
    end
    Intro.active = true
    Intro.stage = 0
    Intro.t0 = clock() + 0.1
end

function Intro.render(now)
    local T = Intro
    local t = now - T.t0
    local stage = T.stage

    if stage == 0 then
        if t >= 0 then
            T.stage = 1
            Anim.to(T.aDim, 0.7, 0.45, 2, 0, now)
            Anim.to(T.aLift, 0, 0.7, 7, 0.05, now)
        end
    elseif stage == 1 then
        if t >= 0.95 then
            T.stage = 2
            Anim.to(T.aOpen, 1, 0.7, 8, 0, now)
        end
    elseif stage == 2 then
        if t >= 2.55 then
            T.stage = 3
            Anim.set(T.aOpen, 1)
            Anim.to(T.aLift, -1, 0.45, 9, 0, now)
            Anim.to(T.aDim, 0, 0.5, 2, 0.05, now)
        end
    elseif t >= 3.2 then
        Intro.finish()
        return
    end

    local a = T.aDim
    if a.dirty then
        a.dirty = false
        local dim = T.dim
        if dim ~= nil then pcall(function() dim.BackgroundTransparency = 1 - a.v end) end
    end
    a = T.aLift
    if a.dirty then
        a.dirty = false
        local lift = T.lift
        if lift ~= nil then pcall(function() lift.Position = UDim2.new(0, 0, a.v, 0) end) end
    end
    local open = T.aOpen.v
    if open < 0 then open = 0 elseif open > 1 then open = 1 end
    local x = T.x0 + (T.x1 - T.x0) * open
    if T.word ~= nil then
        pcall(function() T.word.Position = UDim2.new(0.5, math_floor(x + 0.5), 0, 0) end)
    end
    if T.slot ~= nil then
        pcall(function() T.slot.Size = UDim2.new(0, math_floor(T.slotW * open + 0.5), 1, 0) end)
    end
end

HUD.badge = { label = nil, on = false }

function HUD.badge.build(gui)
    HUD.badge.label = Indicators.head
end

function HUD.badge.paint()
    local l = HUD.badge.label
    if l == nil then return end
    pcall(function() l.TextColor3 = Theme.accent end)
end

function HUD.badge.render()
    local l = HUD.badge.label
    if l == nil then return end
    local want = cfg.ind == true and State.ready
    if want ~= HUD.badge.on then
        HUD.badge.on = want
        pcall(function() l.Visible = want end)
    end
end

function HUD.build()
    local gui = new("ScreenGui", {
        Name = "PhobiaHUD", ResetOnSpawn = false, IgnoreGuiInset = true,
        DisplayOrder = 60, ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    })
    HUD.gui = gui
    mount(gui)
    local ok, err = pcall(Screen.build, gui)
    if not ok then report("screen", err); Screen.root = nil end
    ok, err = pcall(Arrows.build, gui)
    if not ok then report("arrows", err); Arrows.root = nil end
    ok, err = pcall(Cross.build, gui)
    if not ok then report("crosshair", err); Cross.root = nil end
    ok, err = pcall(Indicators.build, gui)
    if not ok then report("indicators", err); Indicators.root = nil end
    ok, err = pcall(HUD.badge.build, gui)
    if not ok then report("badge", err); HUD.badge.label = nil end
    ok, err = pcall(Logs.build, gui)
    if not ok then report("logs", err); Logs.root = nil end
    ok, err = pcall(DmgNum.build, gui)
    if not ok then report("damage numbers", err); DmgNum.root = nil end
    ok, err = pcall(Panel.build, Binds.panel, gui)
    if not ok then report("keybinds", err); Binds.panel.frame = nil end
    ok, err = pcall(Panel.build, Board.panel, gui)
    if not ok then report("statistics", err); Board.panel.frame = nil end
    ok, err = pcall(TargetHud.build, gui)
    if not ok then report("target hud", err); TargetHud.card = nil end
    ok, err = pcall(Watermark.build, gui)
    if not ok then report("watermark", err); Watermark.bar = nil end
    ok, err = pcall(Island.build, gui)
    if not ok then report("island", err); Island.root = nil end
end
end

local Fx = {
    canRing = r3d ~= nil and type(r3d.ring) == "function",
    canLine = r3d ~= nil and type(r3d.line) == "function",
    pool = {}, n = 0, cursor = 0,
    grounded = true, airAt = 0, landAt = 0, jumpAt = 0, stepAt = 0, lastTick = 0,
    jumped = false, groundAt = 0, chain = 0, lastVY = nil,
}
do
local KILL_MODES = { Ascend = 1, Shockwave = 2, Pillar = 3, Helix = 4, Burst = 5, Lightning = 6, Tornado = 7, Nova = 8 }
local HIT_MODES = { Spark = 1, Ring = 2, Cross = 3 }
local RING_STYLES = { Glow = 1, Double = 2, Ripple = 3, Vortex = 4, Pulse = 5 }

local DIRS = {
    0.312, 0.95, 0.0, -0.379, 0.858, 0.347, 0.056, 0.765, -0.641, 0.45, 0.673, 0.587, -0.802, 0.581, -0.142,
    0.736, 0.488, -0.468, -0.238, 0.396, 0.887, -0.439, 0.304, -0.845, 0.918, 0.212, 0.335, -0.918, 0.119, 0.379,
    0.424, 0.027, -0.905, 0.299, -0.065, 0.952, -0.854, -0.158, -0.495, 0.946, -0.25, -0.208,
}

for i = 1, 20 do
    Fx.pool[i] = { on = false, kind = 0, mode = 1, t0 = 0, life = 1, x = 0, y = 0, z = 0, scale = 1, seed = 0, ox = {}, oz = {} }
    Fx.order = Fx.order or {}
end

local ring, line = nil, nil
local fxOpen = false

local FXB = { max = 4, cap = 4, used = 0, at = -1, perSec = 420 }
LastNow = 0

function FXB.startAllowed(now, gap, slot)
    local holds = FXB.holds
    if holds == nil then holds = {} FXB.holds = holds end
    local last = holds[slot or "fx"]
    if last ~= nil and now - last < (gap or 0.05) then return false end
    holds[slot or "fx"] = now
    return true
end

if Fx.canRing then ring = r3d.ring end
if Fx.canLine then line = r3d.line end

local function outCubic(u)
    local v = 1 - u
    return 1 - v * v * v
end

local function outQuint(u)
    local v = 1 - u
    return 1 - v * v * v * v * v
end

local function fade(u)
    local v = 1 - u
    return v * v * (3 - 2 * v)
end

local FxBudget = FXB
function FxBudget.reset(now)
    if now ~= FxBudget.at then
        FxBudget.at = now
        FxBudget.used = 0
    end
end
function FxBudget.left()
    return FxBudget.max - FxBudget.used
end

local function glowRing(x, y, z, radius, thick, alpha, color, max)
    if alpha <= 0.02 then return end
    if not fxOpen then return end
    FxBudget.used = FxBudget.used + 3
    local p = Vector3.new(x, y, z)
    if not pcall(ring, p, radius, thick, color, 1 - alpha, true) then Fx.drawFails = (Fx.drawFails or 0) + 1 end
    if FxGov ~= nil and FxGov >= 1 then return end
    if not pcall(ring, p, radius, thick * 2.8, color, 1 - alpha * 0.38, true) then Fx.drawFails = (Fx.drawFails or 0) + 1 end
    if not pcall(ring, p, radius, thick * 5.5, color, 1 - alpha * 0.15, true) then Fx.drawFails = (Fx.drawFails or 0) + 1 end
end

local function thinRing(x, y, z, radius, thick, alpha, color)
    if alpha <= 0.02 then return end
    if not fxOpen then return end
    FxBudget.used = FxBudget.used + 1
    if not pcall(ring, Vector3.new(x, y, z), radius, thick, color, 1 - alpha, true) then Fx.drawFails = (Fx.drawFails or 0) + 1 end
end

local function seg(ax, ay, az, bx, by, bz, thick, alpha, color)
    if alpha <= 0.02 then return end
    if not fxOpen then return end
    FxBudget.used = FxBudget.used + 1
    if not pcall(line, Vector3.new(ax, ay, az), Vector3.new(bx, by, bz), color, thick, 1 - alpha, true) then Fx.drawFails = (Fx.drawFails or 0) + 1 end
end

local function take(kind, mode, life, x, y, z, now)
    local F = Fx
    local c, oldestGround, oldestAny = nil, nil, nil
    for i = 1, #F.pool do
        local q = F.pool[i]
        if q ~= nil then
            if not q.on then c = i break end
            if oldestAny == nil or q.t0 < F.pool[oldestAny].t0 then oldestAny = i end
            if q.kind == 3 and (oldestGround == nil or q.t0 < F.pool[oldestGround].t0) then oldestGround = i end
        end
    end
    c = c or oldestGround or oldestAny or 1
    F.cursor = c
    local m = F.pool[c]
    if m == nil then
        m = { on = false, kind = 0, mode = 1, t0 = 0, life = 1, x = 0, y = 0, z = 0, scale = 1, seed = 0 }
        F.pool[c] = m
    end
    if not m.on then F.n = F.n + 1 end
    m.on = true
    m.tick = nil
    m.drew = false
    m.held = false
    m.kind = kind
    m.mode = mode
    m.life = life
    m.t0 = now
    m.x = x
    m.y = y
    m.z = z
    m.scale = 1
    m.seed = ((math.floor(now * 60) * 31 + c * 57) % 628) / 100
    return m
end

local function killAscend(m, age, color)
    local x, y, z = m.x, m.y, m.z
    for k = 0, 2 do
        local u = age / 0.82 - k * 0.09
        if u > 0 and u < 1 then
            local e = 1 - (1 - u) * (1 - u)
            thinRing(x, y + 0.1 + e * 4.4, z, 0.8 + e * 1.8, 0.08, (u + 0.1) * 0.9, color)
        end
    end
    if line ~= nil and age < 0.6 then
        local u = age / 0.6
        local e = outCubic(u)
        seg(x, y, z, x, y + 4 + 12 * e, z, 0.1, 0.2 + u * 0.8, color)
    end
end

local function killShockwave(m, age, color)
    local x, y, z = m.x, m.y + 0.08, m.z
    for k = 0, 2 do
        local u = (age - k * 0.14) / 0.72
        if u > 0 and u < 1 then
            glowRing(x, y, z, 0.5 + outQuint(u) * 7.5, 0.05 + 0.13 * (1 - u), fade(u), color)
        end
    end
    if line ~= nil and age < 0.3 then
        local u = age / 0.3
        seg(x, y, z, x, y + 2 + 5 * outCubic(u), z, 0.26, fade(u) * 0.8, Theme.light)
    end
end

local function killPillar(m, age, color)
    local x, y, z = m.x, m.y, m.z
    local grow = age < 0.35 and outCubic(age / 0.35) or 1
    local a = age < 0.45 and 1 or fade((age - 0.45) / 0.65)
    local h = 17 * grow
    if line ~= nil then
        local spin = m.seed + age * 1.6
        for i = 0, 5 do
            local ang = spin + i * (math.pi / 3)
            local px, pz = x + math_cos(ang) * 0.85, z + math_sin(ang) * 0.85
            seg(px, y, pz, px, y + h, pz, 0.06, a * 0.85, color)
        end
        seg(x, y, z, x, y + h, z, 0.3, a * 0.3, Theme.light)
    end
    for k = 0, 1 do
        local u = (age - k * 0.22) / 0.8
        if u > 0 and u < 1 then
            thinRing(x, y + outCubic(u) * 16, z, 1.15, 0.07, fade(u), color)
        end
    end
    if age < 0.7 then
        local u = age / 0.7
        glowRing(x, y + 0.08, z, 1.2 + outQuint(u) * 1.6, 0.08, fade(u), color)
    end
end

local function killHelix(m, age, color)
    if line == nil then
        killAscend(m, age, color)
        return
    end
    local x, y, z = m.x, m.y, m.z
    local reveal = age < 0.55 and outCubic(age / 0.55) or 1
    local a = fade(age / 1.2)
    for strand = 0, 1 do
        local base = m.seed + strand * math.pi + age * 4.2
        local px, py, pz = x + math_cos(base) * 2, y + 0.2, z + math_sin(base) * 2
        for i = 1, 16 do
            local s = i / 16
            if s > reveal then break end
            local ang = base + s * 8.2
            local rad = 2 - 0.75 * s
            local qx, qy, qz = x + math_cos(ang) * rad, y + 0.2 + s * 7.4, z + math_sin(ang) * rad
            if s + 0.0625 > reveal and reveal < 1 then
                seg(px, py, pz, qx, qy, qz, 0.14, a, Theme.light)
            else
                seg(px, py, pz, qx, qy, qz, 0.09, a * (1 - 0.5 * s), color)
            end
            px, py, pz = qx, qy, qz
        end
    end
    if age < 0.6 then
        local u = age / 0.6
        glowRing(x, y + 0.08, z, 1.3 + outQuint(u) * 1.5, 0.07, fade(u), color)
    end
end

local function killBurst(m, age, color)
    local x, y, z = m.x, m.y, m.z
    local u = age / 0.8
    local e = outQuint(u)
    local a = fade(u)
    if line ~= nil then
        local cy = y + 2.6
        local near, far = 0.5 + 6.2 * e, 0.5 + 6.2 * e + 0.3 + 1.7 * (1 - u)
        local cs, sn = math_cos(m.seed), math_sin(m.seed)
        for i = 0, 13 do
            local dx, dy, dz = DIRS[i * 3 + 1], DIRS[i * 3 + 2], DIRS[i * 3 + 3]
            local rx, rz = dx * cs - dz * sn, dx * sn + dz * cs
            seg(x + rx * near, cy + dy * near, z + rz * near, x + rx * far, cy + dy * far, z + rz * far, 0.07, a, i % 3 == 0 and Theme.light or color)
        end
    end
    glowRing(x, y + 0.08, z, 0.6 + e * 3.4, 0.09, a, color)
end

local function killLightning(m, age, color)
    local x, y, z = m.x, m.y, m.z
    if line ~= nil then
        local k = 0
        if age < 0.11 then
            k = 1
        elseif age > 0.15 and age < 0.25 then
            k = -0.7
        elseif age > 0.29 and age < 0.4 then
            k = 0.85
        end
        if k ~= 0 then
            local a = k == 1 and 1 or (k < 0 and 0.85 or 0.6)
            local ox, oz = m.ox, m.oz
            local px, py, pz = x, y + 27, z
            for i = 1, 9 do
                local f = i / 9
                local qx, qy, qz = x + ox[i] * k, y + 27 * (1 - f), z + oz[i] * k
                seg(px, py, pz, qx, qy, qz, 0.11, a, Theme.light)
                seg(px, py, pz, qx, qy, qz, 0.42, a * 0.28, color)
                px, py, pz = qx, qy, qz
            end
            local bx, by, bz = x + ox[4] * k, y + 27 * (1 - 4 / 9), z + oz[4] * k
            seg(bx, by, bz, bx + oz[6] * 1.6 * k, by - 4.5, bz - ox[6] * 1.6 * k, 0.07, a * 0.7, Theme.light)
        end
    end
    for i = 0, 1 do
        local u = (age - i * 0.1) / 0.6
        if u > 0 and u < 1 then
            glowRing(x, y + 0.08, z, 0.4 + outQuint(u) * 4.6, 0.1 * (1 - u) + 0.04, fade(u), color)
        end
    end
end

local function killTornado(m, age, color)
    local x, y, z = m.x, m.y, m.z
    local grow = age < 0.45 and outCubic(age / 0.45) or 1
    local a = fade(age / 1.3)
    local spin = m.seed + age * 9
    for k = 0, 8 do
        local f = k / 8
        local sway = 0.4 * f
        thinRing(x + math_sin(spin + k * 0.9) * sway, y + 0.15 + f * 7 * grow, z + math_cos(spin + k * 0.9) * sway,
            (0.45 + 2.4 * f) * (0.75 + 0.25 * grow), 0.07, a * (1 - 0.35 * f), color)
    end
end

local function killNova(m, age, color)
    local x, y, z = m.x, m.y + 2.6, m.z
    local u = age / 0.9
    local radius = 0.5 + outQuint(u) * 4.4
    local a = fade(u)
    glowRing(x, y, z, radius, 0.07, a, color)
    thinRing(x, y + radius * 0.5, z, radius * 0.866, 0.06, a * 0.85, color)
    thinRing(x, y + radius * 0.866, z, radius * 0.5, 0.06, a * 0.7, color)
    if radius * 0.5 < 2.5 then thinRing(x, y - radius * 0.5, z, radius * 0.866, 0.06, a * 0.85, color) end
    if radius * 0.866 < 2.5 then thinRing(x, y - radius * 0.866, z, radius * 0.5, 0.06, a * 0.7, color) end
end

local KILL = { killAscend, killShockwave, killPillar, killHelix, killBurst, killLightning, killTornado, killNova }
local KILL_LIFE = { 1.0, 1.0, 1.1, 1.2, 0.8, 0.75, 1.3, 0.9 }

function Fx.kill(x, y, z, now)
    if not Fx.canRing then return end
    if not FXB.startAllowed(now, 0.04, "kill") then return end
    local mode = KILL_MODES[cfg.kfx_mode]
    if mode == nil then mode = math_random(1, 8) end
    local m = take(1, mode, KILL_LIFE[mode], x, y, z, now)
    if mode == 6 then
        for i = 1, 9 do
            local k = i == 9 and 0 or 1
            m.ox[i] = (math_random() * 2 - 1) * 1.5 * k
            m.oz[i] = (math_random() * 2 - 1) * 1.5 * k
        end
    end
end

local function hitSpark(m, age, color)
    local x, y, z = m.x, m.y, m.z
    if line == nil then
        local u0 = age / 0.42
        glowRing(x, y, z, 0.15 + outQuint(u0) * 1.6, 0.05, fade(u0), color)
        return
    end
    local u = age / 0.42
    local e = outQuint(u)
    local a = fade(u)
    local near, far = 0.15 + 1.5 * e, 0.4 + 2.1 * e
    local cs, sn = math_cos(m.seed), math_sin(m.seed)
    for i = 0, 7 do
        local dx, dy, dz = DIRS[i * 3 + 1], DIRS[i * 3 + 2] - 0.3, DIRS[i * 3 + 3]
        local rx, rz = dx * cs - dz * sn, dx * sn + dz * cs
        seg(x + rx * near, y + dy * near, z + rz * near, x + rx * far, y + dy * far, z + rz * far, 0.05, a, color)
    end
end

local function hitRing(m, age, color)
    local u = age / 0.45
    glowRing(m.x, m.y, m.z, 0.15 + outQuint(u) * 1.5, 0.05, fade(u), color)
end

local function hitCross(m, age, color)
    local x, y, z = m.x, m.y, m.z
    if line == nil then
        local u0 = age / 0.45
        thinRing(x, y, z, 0.2 + outQuint(u0) * 1.3, 0.06, fade(u0), color)
        return
    end
    local u = age / 0.45
    local l = 0.25 + 0.75 * (1 - outCubic(u))
    local a = fade(u)
    seg(x - l, y, z, x + l, y, z, 0.05, a, color)
    seg(x, y - l, z, x, y + l, z, 0.05, a, color)
    seg(x, y, z - l, x, y, z + l, 0.05, a, color)
end

local HIT = { hitSpark, hitRing, hitCross }

function Fx.hit(x, y, z, now)
    if not Fx.canRing then return end
    if not FXB.startAllowed(now, 0.02, "hit") then return end
    take(2, HIT_MODES[cfg.hfx_mode] or 1, 0.46, x, y, z, now)
end

local function groundRing(m, age, color)
    local x, y, z = m.x, m.y + 0.06, m.z
    local s = m.scale
    local u = age / m.life
    local mode = m.mode
    local cap = FxBudget.max
    if mode == 1 then
        glowRing(x, y, z, (0.55 + outQuint(u) * 2.9) * s, 0.05 + 0.09 * (1 - u), fade(u), color, cap)
    elseif mode == 2 then
        glowRing(x, y, z, (0.55 + outQuint(u) * 2.9) * s, 0.05 + 0.08 * (1 - u), fade(u), color, cap)
        local v = (age - 0.13) / (m.life - 0.13)
        if v > 0 and v < 1 then
            glowRing(x, y, z, (0.35 + outQuint(v) * 1.9) * s, 0.04 + 0.05 * (1 - v), fade(v) * 0.8, Theme.light, cap)
        end
    elseif mode == 3 then
        for k = 0, 2 do
            local v = (age - k * 0.11) / (m.life - 0.22)
            if v > 0 and v < 1 then
                thinRing(x, y, z, (0.4 + outQuint(v) * 3.3) * s, 0.06, fade(v) * (1 - k * 0.22), color)
            end
        end
    elseif mode == 4 then
        glowRing(x, y, z, (0.45 + outCubic(u) * 1.35) * s, 0.05 + 0.07 * (1 - u), fade(u), color, cap)
        local spin = m.seed + age * 7.5
        for k = 0, 2 do
            local v = (age - k * 0.07) / (m.life - 0.14)
            if v > 0 and v < 1 then
                local r = (0.55 + outCubic(v) * 2.2) * s
                local a = spin + k * 2.0944
                local px, pz = x + math_cos(a) * r, z + math_sin(a) * r
                glowRing(px, y, pz, r * 0.45, 0.05 + 0.04 * (1 - v), fade(v) * 0.85, Theme.light, cap)
                thinRing(px, y, pz, r * 0.28, 0.07, fade(v) * 0.7, color)
            end
        end
    else
        local beat = u * 3
        local idx = math_floor(beat)
        for k = 0, 2 do
            local v = (age - k * 0.12) / m.life
            if v > 0 and v < 1 then
                local r = (0.5 + outQuint(v) * 3.1) * s
                local strong = (k == idx % 3) and 1 or 0.55
                thinRing(x, y, z, r, 0.08, fade(v) * strong, color)
                glowRing(x, y, z, r * 0.96, 0.03, fade(v) * 0.35 * strong, Theme.light, cap)
            end
        end
    end
end

function Fx.circle(x, y, z, now, scale, life)
    if not Fx.canRing then return end
    local lift = cfg.fx_lift
    if type(lift) == "number" and lift ~= 0 then y = y + lift end
    local mode = RING_STYLES[cfg.jump_style] or 1
    local m = take(3, mode, life, x, y, z, now)
    m.scale = scale
    m.style = mode
    if m.src == nil or m.src ~= 1 then m.src = 0 end
    return m
end

local function velocityY() return movement.get_velocity().Y end

local function fireJump(now)
    local F = Fx
    local chained = F.jumpAt > 0 and now - F.jumpAt < 0.75
    F.jumped = true
    F.jumpAt = now
    if chained then
        F.chain = F.chain + 1
    else
        F.chain = 1
    end
    local x, y, z = Me.feet(now)
    if x == nil then return end
    F.jumpX, F.jumpZ = x, z
    if chained then
        F.liveJump = F.circle(x, y, z, now, 1.18, 0.95)
    else
        F.liveJump = F.circle(x, y, z, now, 1, 0.8)
    end
end

function Fx.tick(now)
    local F = Fx
    local g = State.grounded
    if now - F.lastTick > 0.25 then F.grounded = g end
    F.lastTick = now

    local vy
    if has(movement, "get_velocity") then
        local ok, v = pcall(velocityY)
        if ok and type(v) == "number" then vy = v end
    end

    if g ~= F.grounded then
        F.grounded = g
        if not g then
            F.airAt = now
            local fresh = F.groundAt == 0 or now - F.groundAt > 0.03
            if cfg.jump and State.alive and fresh and not F.jumped and (vy == nil or vy >= -4) then
                fireJump(now)
            end
        else
            F.groundAt = now
            F.jumped = false
            F.landAt = now
            if cfg.jump and cfg.jump_land and State.alive and now - F.airAt > 0.2 then
                local x, y, z = Me.feet(now)
                if x ~= nil then F.circle(x, y, z, now, 1.15, 0.7) end
            end
        end
    end
    if cfg.jump and State.alive and vy ~= nil then
        local lift = cfg.jump_vy
        if type(lift) ~= "number" or lift < 5 then lift = 20 end
        if vy > lift and (F.lastVY == nil or F.lastVY <= lift) and now - F.jumpAt > 0.12 and not F.jumped then
            fireJump(now)
        elseif vy < 0 then
            F.jumped = false
        end
        F.lastVY = vy
    end
    if cfg.steps and g and State.alive and type(State.speed) == "number" and State.speed > 6 and now >= F.stepAt then
        F.stepAt = now + 0.3
        local x, y, z = Me.feet(now)
        if x ~= nil then
            local sm = F.circle(x, y, z, now, 0.42, 0.5)
            if sm ~= nil then sm.src = 1 end
            F.stepX, F.stepZ, F.stepAcc = x, z, 0
        end
    elseif cfg.steps and g and State.alive and now >= F.stepAt then
        local okS, x, y, z = pcall(Me.feet, now)
        if okS and x ~= nil then
            if F.stepX ~= nil then
                local dx, dz = x - F.stepX, z - F.stepZ
                F.stepAcc = (F.stepAcc or 0) + math.sqrt(dx * dx + dz * dz)
                if F.stepAcc >= 2.6 then
                    F.stepAcc = 0
                    F.stepAt = now + 0.12
                    local sm = F.circle(x, y, z, now, 0.42, 0.5)
                    if sm ~= nil then sm.src = 1 end
                end
            end
            F.stepX, F.stepZ = x, z
        end
    end
end

Fx.hatPhase = 0
function Fx.hatDraw(now)
    if cfg["hat"] ~= true then return end
    if get_hitbox == nil or not Fx.canRing then return end
    local lp = entity and entity.get_local_player and entity.get_local_player()
    if lp == nil then return end
    local okH, head = pcall(get_hitbox, lp, "head")
    if not okH or head == nil or not isVec(head) then return end
    local cam = cameraPosition()
    if cam ~= nil and isVec(cam) then
        local dx, dy, dz = cam.X - head.X, cam.Y - head.Y, cam.Z - head.Z
        if dx * dx + dy * dy + dz * dz < 1.9 then return end
    end
    Fx.hatPhase = (Fx.hatPhase or 0) + 0.014
    local mode = cfg["hat_color"] or "Theme"
    local col
    if mode == "Rainbow" then
        col = Color3.fromHSV((now * 0.3) % 1, 0.75, 1)
    elseif mode == "Pulse" then
        col = Color3.fromHSV((now * 0.12) % 1, 0.6, 1)
    else
        col = Theme.accent
    end
    if col == nil then return end
    local alpha = ((cfg["hat_op"] or 55) / 100) * 0.85
    if alpha <= 0.02 then return end
    local style = cfg["hat_style"] or "Cone"
    local R = (cfg["hat_radius"] or 15) / 10
    local H = (cfg["hat_height"] or 7) / 10
    local base = Vector3.new(head.X, head.Y + 0.55, head.Z)
    local top = Vector3.new(head.X, head.Y + 0.55 + H, head.Z)
    if style == "Disc" then
        glowRing(base.X, base.Y + 0.12, base.Z, R * 1.15, 0.5, alpha, col, 1)
        if line ~= nil then
            for k = 0, 5 do
                local a = k * 1.047 + Fx.hatPhase
                pcall(line, base, Vector3.new(base.X + math_cos(a) * R * 1.15, base.Y + 0.12, base.Z + math_sin(a) * R * 1.15), col, 1 - alpha, 2)
            end
        end
        return
    end
    if style == "Halo" then
        glowRing(top.X, top.Y + 0.1, top.Z, R * 0.85, 0.7, alpha, col, 1)
        glowRing(top.X, top.Y + 0.1, top.Z, R * 1.12, 0.22, alpha * 0.6, col, 1)
        return
    end
    local sph = r3d ~= nil and type(r3d.sphere) == "function" and r3d.sphere or nil
    local steps = 14
    local segH = H / steps
    for k = 0, steps - 1 do
        local tm = (k + 0.5) / steps
        local r = R * (1 - tm * 0.97)
        local y = base.Y + H * tm
        local aHere = alpha * (0.8 + 0.2 * tm)
        local pp = Vector3.new(base.X, y, base.Z)
        if not pcall(ring, pp, r, segH * 2.3, col, 1 - aHere, true) then
            Fx.drawFails = (Fx.drawFails or 0) + 1
        end
    end
    if sph ~= nil then
        pcall(sph, top, 0.1, col, 1 - alpha, true)
    end
    glowRing(base.X, base.Y, base.Z, R * 1.02, 0.22, alpha, col, 1)
    if line ~= nil then
        for k = 0, 5 do
            local a = k * 1.047 + Fx.hatPhase * 0.6
            pcall(line, Vector3.new(base.X + math_cos(a) * R, base.Y, base.Z + math_sin(a) * R), top, col, 1 - alpha * 0.85, 2)
        end
    end
end

-- Hand-held grenade preview, based on SharedEngine.q's launch and 64 Hz step.
-- Recomputed at 8 Hz only while equipped; drawing uses a short sampled path.
local Grenade = { nextAt = 0, points = nil, active = false, rayParams = nil, lastError = nil }
Fx.grenade = Grenade

function Grenade.isClip(instance)
    local node = instance
    for _ = 1, 32 do
        if node == nil or node == workspace then break end
        local name = node.Name
        if node:GetAttribute("Clip") == true or (type(name) == "string" and string_find(string_lower(name), "clip", 1, true)) then return true end
        node = node.Parent
    end
    return false
end

function Grenade.raycast(origin, delta, params)
    local distance = delta.Magnitude
    if distance < 0.0001 then return nil end
    local unit = delta / distance
    local start, remaining = origin, distance
    for _ = 1, 8 do
        local hit = workspace:Raycast(start, unit * remaining, params)
        if hit == nil then return nil end
        if not Grenade.isClip(hit.Instance) then return hit end
        local used = (hit.Position - start).Magnitude + 0.02
        remaining = remaining - used
        if remaining <= 0.0001 then return nil end
        start = hit.Position + unit * 0.02
    end
    return nil
end

function Grenade.simulate(eye, look, playerVelocity, kind, raycast)
    local pitch = math.asin(clamp(look.Y, -1, 1))
    local yaw = math_atan2(-look.X, -look.Z)
    local pitchDeg = math.deg(pitch)
    local angle = math.rad(pitchDeg + (90 - math_abs(pitchDeg)) * (2 / 15))
    local cp = math_cos(angle)
    local direction = Vector3.new(-math_sin(yaw) * cp, math_sin(angle), -math_cos(yaw) * cp)
    if playerVelocity.Magnitude > 35 then playerVelocity = playerVelocity.Unit * 35 end
    local pos = eye + direction * 1.25 + Vector3.new(0, -0.2, 0)
    local velocity = direction * 62 + playerVelocity * 1.25
    local points = { eye, pos }
    local bounces = {}
    local dt = 1 / 64
    local steps = kind == "molotov" and 128 or 116
    local lastHit = nil
    for i = 1, steps do
        local drag = 1 - 0.04 * dt
        velocity = Vector3.new(velocity.X * drag, (velocity.Y - 23.48 * dt) * drag, velocity.Z * drag)
        local delta = velocity * dt
        local len = delta.Magnitude
        if len < 0.0001 then break end
        local hit = raycast(pos, delta * (1 + 0.35 / len))
        local stopped = false
        if hit ~= nil then
            local n = hit.Normal
            local dot = velocity:Dot(n)
            if dot < 0 then
                velocity = velocity * 0.65 - n * (dot * 1.1)
                if n.Y >= 0.7 then
                    local speed2 = velocity:Dot(velocity)
                    if speed2 < 0.36 then
                        velocity = Vector3.new(0, 0, 0)
                        stopped = true
                    elseif speed2 < 3.24 then
                        velocity = (velocity - n * velocity:Dot(n)) * 0.3
                    end
                end
            end
            pos = hit.Position + n * 0.35
            lastHit = hit.Position
            if #bounces < 12 then bounces[#bounces + 1] = hit.Position end
            if kind == "molotov" and n.Y >= 0.65 then
                pos = hit.Position
                stopped = true
            end
        else
            pos = pos + delta
        end
        if i % 3 == 0 or hit ~= nil or stopped or i == steps then points[#points + 1] = pos end
        if stopped then break end
    end
    if points[#points] ~= pos then points[#points + 1] = pos end
    return points, pos, lastHit, bounces
end

function Grenade.update(now)
    if cfg.grenade_trajectory ~= true then
        Grenade.points, Grenade.active, Grenade.nextAt = nil, false, 0
        return
    end
    if now < Grenade.nextAt then return end
    Grenade.nextAt = now + 0.125
    local okW, w = pcall(weapon.get_active)
    if not okW or type(w) ~= "table" then Grenade.points, Grenade.active = nil, false return end
    local id = string_lower(tostring(w.id or w.name or ""))
    local typ = string_lower(tostring(w.type or w.category or ""))
    local kind
    if string_find(id, "molotov", 1, true) then kind = "molotov"
    elseif id == "he" or string_find(id, "grenade", 1, true) or typ == "grenade" then kind = "he" end
    if kind == nil then Grenade.points, Grenade.active = nil, false return end
    local camera = workspace.CurrentCamera
    if camera == nil then Grenade.points, Grenade.active = nil, false return end
    local cf = camera.CFrame
    local eye, look = cf.Position, cf.LookVector
    if not isVec(eye) or not isVec(look) then Grenade.points, Grenade.active = nil, false return end
    local v = Vector3.new(0, 0, 0)
    if has(movement, "get_velocity") then
        local okV, value = pcall(movement.get_velocity)
        if okV and isVec(value) then v = value end
    end
    local params = Grenade.rayParams
    if params == nil then
        params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        Grenade.rayParams = params
    end
    local filter = {}
    local character = LP and LP.Character
    if character ~= nil then filter[#filter + 1] = character end
    local characters = workspace:FindFirstChild("Characters")
    if characters ~= nil then filter[#filter + 1] = characters end
    params.FilterDescendantsInstances = filter
    local points, last, hit, bounces = Grenade.simulate(eye, look, v, kind, function(a, d)
        return Grenade.raycast(a, d, params)
    end)
    Grenade.points, Grenade.final, Grenade.lastHit = points, last, hit
    Grenade.bounces, Grenade.kind = bounces, kind
    Grenade.active = true
end

function Grenade.draw(now)
    if cfg.grenade_trajectory ~= true then Grenade.update(now) return end
    local ok, err = pcall(Grenade.update, now)
    if not ok then
        Grenade.points, Grenade.active = nil, false
        Grenade.lastError = tostring(err)
        Grenade.nextAt = now + 1
        return
    end
    local pts = Grenade.points
    if not Grenade.active or pts == nil or line == nil then return end
    for i = 2, #pts do
        local a, b = pts[i - 1], pts[i]
        -- LineHandleAdornment thickness is in pixels, not world studs.
        seg(a.X, a.Y, a.Z, b.X, b.Y, b.Z, 2, 0.95, Theme.accent)
    end
    if ring ~= nil then
        local bounces = Grenade.bounces or {}
        for i = 1, #bounces do
            local p = bounces[i]
            thinRing(p.X, p.Y + 0.04, p.Z, 0.35, 0.08, 0.85, Theme.light)
        end
        local endPos = Grenade.final
        if endPos ~= nil then
            local radius = Grenade.kind == "molotov" and cfg.grenade_fire_radius or cfg.grenade_he_radius
            if type(radius) ~= "number" then radius = Grenade.kind == "molotov" and 10 or 18 end
            radius = clamp(radius, 1, 60)
            thinRing(endPos.X, endPos.Y, endPos.Z, radius, 0.14, 0.8, Theme.accent)
            thinRing(endPos.X, endPos.Y + 0.02, endPos.Z, 0.45, 0.09, 0.9, Theme.light)
        end
    end
end

function Fx.render(now, dt)
    local F = Fx
    local PK = Rage.aiPeekState
    local peekVisible = PK ~= nil and PK.phase ~= nil and PK.phase ~= "idle" and PK.origin ~= nil
    if F.n == 0 and cfg.hat ~= true and cfg.traj ~= true and cfg.grenade_trajectory ~= true and not peekVisible then return end
    if ring == nil and r3d ~= nil and type(r3d.ring) == "function" then
        ring = r3d.ring
        F.canRing = true
    end
    if line == nil and r3d ~= nil and type(r3d.line) == "function" then
        line = r3d.line
        F.canLine = true
    end
    if not F.canRing then
        if F.canLine and cfg.grenade_trajectory == true then
            FxBudget.used = 0
            fxOpen = true
            Grenade.draw(now)
            fxOpen = false
        end
        return
    end
    FxBudget.used = 0
    FxBudget.at = now
    fxOpen = true
    if F.n > 0 then
        local n = 0
        local color = Theme.accent
        local pool = F.pool
        for i = 1, #pool do
            local m = pool[i]
            if m ~= nil and m.on then
                local age = now - m.t0
                local kind = m.kind
                if age >= m.life or age < 0 or (kind == 1 and not cfg.kfx) or (kind == 2 and not cfg.hfx) then
                    m.on = false
                else
                    n = n + 1
                    if kind == 1 then
                        Fx.killDrawn = (Fx.killDrawn or 0) + 1
                        KILL[m.mode](m, age, color)
                    elseif kind == 2 then
                        Fx.hitDrawn = (Fx.hitDrawn or 0) + 1
                        HIT[m.mode](m, age, color)
                    else
                        if m.src == 1 then
                            Fx.stepDrawn = (Fx.stepDrawn or 0) + 1
                        else
                            Fx.jumpDrawn = (Fx.jumpDrawn or 0) + 1
                        end
                        m.drew = true
                        if not (FxGov ~= nil and FxGov >= 2 and m.src == 1) then
                            groundRing(m, age, color)
                        end
                    end
                end
            end
        end
        F.n = n
    end
    Fx.hatDraw(now)
    Grenade.draw(now)
    if PK ~= nil and PK.phase ~= nil and PK.phase ~= "idle" and PK.origin ~= nil then
        local origin = PK.origin
        local home = Color3.fromRGB(110, 180, 255)
        local colPk = PK.phase == "out" and Color3.fromRGB(255, 190, 90)
            or Color3.fromRGB(120, 255, 170)
        local pulse = 0.75 + 0.15 * math_sin(now * 4)
        -- Blue marker always identifies the position where the key was pressed.
        glowRing(origin.X, origin.Y + 0.12, origin.Z, 0.65, 0.12, pulse, home, 1)
        thinRing(origin.X, origin.Y + 0.14, origin.Z, 1.02, 0.07, 0.62, home)
        if line ~= nil then
            seg(origin.X, origin.Y + 0.15, origin.Z,
                origin.X, origin.Y + 1.15, origin.Z, 0.08, 0.85, home)
        end
        if PK.dest ~= nil then
            local dest = PK.dest
            glowRing(dest.X, dest.Y + 0.12, dest.Z, 0.55, 0.12, 0.8, colPk, 1)
            thinRing(dest.X, dest.Y + 0.14, dest.Z, 0.85, 0.07, 0.5, colPk)
            if line ~= nil then
                seg(origin.X, origin.Y + 0.12, origin.Z,
                    dest.X, dest.Y + 0.12, dest.Z, 0.07, 0.65, colPk)
                if PK.hitPoint ~= nil and PK.destEyeY ~= nil then
                    seg(dest.X, PK.destEyeY, dest.Z, PK.hitPoint.X, PK.hitPoint.Y,
                        PK.hitPoint.Z, 0.04, 0.45, colPk)
                end
            end
        end
    end
    if cfg.traj and API3.predict ~= nil then
        if not pcall(function()
            local player, pos, foot = nil, nil, 0
            local s = Resolver.target
            if s ~= nil and s.alive and s.player ~= nil then
                player, pos, foot = s.player, s.pos, s.foot or 0
            end
            if player == nil then
                local okT, tgt = pcall(rage.get_target)
                if okT and type(tgt) == "table" and tgt.player ~= nil then
                    player = tgt.player
                    if Resolver.states ~= nil then
                        for _, st in pairs(Resolver.states) do
                            if st.player == player and st.alive then
                                pos, foot = st.pos, st.foot or 0
                                break
                            end
                        end
                    end
                    if not Me.isVec(pos) then
                        local info = get_info(player)
                        if type(info) == "table" then pos = info.position end
                    end
                end
            end
            if player == nil or not Me.isVec(pos) then return end
            local ticks = cfg.traj_ticks
            if type(ticks) ~= "number" then ticks = 16 end
            local fut = API3.predict(player, ticks)
            if not Me.isVec(fut) then return end
            F.trajDrawn = (F.trajDrawn or 0) + 1
            if line ~= nil then
                seg(pos.X, pos.Y - foot + 2.2, pos.Z,
                    fut.X, fut.Y - foot + 2.2, fut.Z, 0.06, 0.8, Theme.accent)
            end
            glowRing(fut.X, fut.Y - foot + 0.08, fut.Z, 0.9, 0.06, 0.85, Theme.light)
        end) then F.trajFails = (F.trajFails or 0) + 1 end
    end
    fxOpen = false

end
end

do
local function applySettings()
    Sound.apply()
    if not cfg.logs then Logs.clear() end
end

local function announce(text, kind, now)
    if State.ready then
        if cfg.island then
            Island.push(text, kind)
        else
            Logs.push(text, kind == 4 and C_BAD or (kind == 3 and C_FAIR or Theme.accent), now)
        end
    end
    log(text, Theme.r, Theme.g, Theme.b)
end

local function runAction(act, now)
    if act == "res_reset" then
        Resolver.resetMemory()
        announce("Resolver memory cleared", 1, now)
    end
end

local function hitboxName(hitbox)
    if type(hitbox) == "string" and #hitbox > 0 then
        local text = string_gsub(hitbox, "_", " ")
        return string_lower(text)
    end
    if type(hitbox) == "number" then return "hitbox " .. hitbox end
    return "body"
end

local function pushLog(hit, name, hitbox, damage, hp, reason, resolverMiss, rec, now)
    local who = plain(name)
    local part = hitboxName(hitbox)
    local text, color, console
    if hit then
        local dmg = "?"
        if type(damage) == "number" then dmg = tostring(math_floor(damage + 0.5)) end
        text = "Hit " .. who .. " in " .. part .. " for " .. dmg
        console = "Hit " .. name .. " in the " .. part .. " for " .. dmg
        color = Theme.accent
        if type(hp) == "number" then
            if hp <= 0 then
                text = text .. " | dead"
                console = console .. " (dead)"
                color = C_GOOD
            else
                local left = math_floor(hp + 0.5)
                text = text .. " | " .. left .. " hp left"
                console = console .. " (" .. left .. " hp left)"
            end
        end
        if cfg.logs and State.ready then Logs.push(text, color, now) end
        if cfg.conlog then log(console, Theme.r, Theme.g, Theme.b) end
    else
        local why = "unknown"
        if reason ~= nil then why = string_lower(tostring(reason)) end
        if why == "?" then why = "unknown" end
        text = "Missed " .. who .. "'s " .. part .. " | " .. plain(why)
        console = "Missed " .. name .. "'s " .. part .. " due to " .. why
        if resolverMiss and rec ~= nil and rec.text ~= nil then
            text = text .. "  " .. rec.text
            console = console .. " [" .. rec.text .. "]"
        end
        if cfg.logs and State.ready and (not resolverMiss or cfg.res_log_miss == true) then
            Logs.push(text, resolverMiss and C_BAD or C_FAIR, now)
        end
        if cfg.conlog then log(console, 245, 104, 120) end
    end
end

local function fireBody(a, b, c, d)
    readEvent(a, b, c, d)
    local target, id, hitbox, point = Config.EV.target, Config.EV.id, Config.EV.hitbox, Config.EV.point
    local now = clock()
    local s = Resolver.fromTarget(target)
    if s == nil and Resolver.active then s = Resolver.target end
    if point ~= nil and not Me.isVec(point) then point = nil end
    local rec = Shots.fire(id, s, targetName(target, s, nil), hitbox, point, now)
    local actualYaw = Config.EV.resolved_yaw
    if rec ~= nil and type(actualYaw) == "number" and actualYaw == actualYaw
        and actualYaw > -1e6 and actualYaw < 1e6 then
        rec.ang = wrap180(actualYaw)
    end
    Stats.shots = Stats.shots + 1
    Stats.dirty = true
end

local function resultBody(hit, a, b, c, d)
    readEvent(a, b, c, d)
    local target, id, hitbox, reason, damage, hpLeft = Config.EV.target, Config.EV.id, Config.EV.hitbox, Config.EV.reason, Config.EV.damage, Config.EV.hp
    local now = clock()
    local s = Resolver.fromTarget(target)
    local rec = Shots.take(id, s, now)
    if s == nil and rec ~= nil then s = rec.s end
    local name = targetName(target, s, rec)
    if hitbox == nil and rec ~= nil then hitbox = rec.hitbox end
    local head = isHead(hitbox)

    local resolverMiss, counted, spread = false, true, false
    if not hit and reason ~= nil then
        local r = string_lower(tostring(reason))
        -- Penablox can append diagnostics, e.g. "spread [hc: 50%]".
        resolverMiss = r == "resolver" or string_sub(r, 1, 9) == "resolver "
        spread = r == "spread" or string_sub(r, 1, 7) == "spread "
        counted = not (r == "death" or string_sub(r, 1, 6) == "death ")
    end
    if spread then
        Resolver.spreadMiss = (Resolver.spreadMiss or 0) + 1
        Resolver.note("spread", tostring(targetName(target, s, rec)) .. " (weapon, angle untouched)")
    end

    if rec ~= nil and rec.s ~= nil and not rec.ambiguous and cfg.res and Resolver.active then
        Resolver.result(rec, hit, head, resolverMiss, now)
    end

    if hit then
        Stats.hits = Stats.hits + 1
        if head then Stats.head = Stats.head + 1 end
        if type(damage) == "number" and damage > 0 then Stats.dealt = Stats.dealt + damage end
    elseif counted then
        Stats.miss = Stats.miss + 1
        if resolverMiss then Stats.rmiss = Stats.rmiss + 1 end
    end
    Stats.dirty = true

    if s ~= nil then
        if hit then
            s.spread = 0
            if s.hcBonus > 0 then s.hcBonus = s.hcBonus - 5 end
            if s.hcBonus < 0 then s.hcBonus = 0 end
        elseif spread then
            s.spread = s.spread + 1
            if s.spread >= 3 then
                s.spread = 0
                s.hcBonus = s.hcBonus + 15
                if s.hcBonus > 40 then s.hcBonus = 40 end
            end
        end
    end

    if hit then
        if cfg.lethal then Rage.learn(hitbox, damage, hpLeft) end
        local killed = type(hpLeft) == "number" and hpLeft <= 0
        if killed and s ~= nil then
            s.alive = false
            s.dormant = false
            if s.dormPrio then
                s.dormPrio = false
                if s.player ~= nil and plist_set ~= nil then pcall(plist_set, s.player, "High priority", false) end
            end
        end
        if cfg.dmgnum then DmgNum.spawn(damage, head, killed, now) end
        if killed then
            Stats.kills = Stats.kills + 1
            if cfg.kfx then
                if s ~= nil and Me.isVec(s.pos) then
                    Fx.kill(s.pos.X, s.pos.Y - s.foot, s.pos.Z, now)
                elseif rec ~= nil and Me.isVec(rec.vpos) then
                    Fx.kill(rec.vpos.X, rec.vpos.Y - 3, rec.vpos.Z, now)
                elseif rec ~= nil and rec.point ~= nil then
                    Fx.kill(rec.point.X, rec.point.Y - (head and 4.6 or 3.4), rec.point.Z, now)
                end
            end
            if State.ready and cfg.island then Island.push("Killed " .. name, 2) end
            if cfg.kill_say and Chat.canSay and now - Chat.lastKill > 0.4 then
                Chat.lastKill = now
                Chat.say(Chat.fill(cfg.kill_text, name, hpLeft, Rage.wepName))
            end
            if cfg.webhook and Net.ready and type(cfg.webhook_url) == "string"
                and cfg.webhook_url:find("^https?://") and now - (Webhook.at or 0) > 1 then
                Webhook.at = now
                local body = Net.encode({ content = "Phobia | killed " .. tostring(name)
                    .. " with " .. tostring(Rage.wepName or "?") })
                if body ~= nil then
                    local okW, goodW = pcall(Net.post, cfg.webhook_url, body)
                    if okW and goodW == true then Webhook.sent = (Webhook.sent or 0) + 1 end
                end
            end
        elseif cfg.hfx and rec ~= nil then
            if rec.point ~= nil then
                Fx.hit(rec.point.X, rec.point.Y, rec.point.Z, now)
            elseif Me.isVec(rec.vpos) then
                Fx.hit(rec.vpos.X, rec.vpos.Y + 3.2, rec.vpos.Z, now)
            end
        end
    end
    if cfg.logs or cfg.conlog then pushLog(hit, name, hitbox, damage, hpLeft, reason, resolverMiss, rec, now) end
end

local function onFire(a, b, c, d)
    if State.dead then return end
    if Rage.aiPeekShot ~= nil then pcall(Rage.aiPeekShot) end
    AA.shotPending = true
    local ok, err = pcall(fireBody, a, b, c, d)
    if not ok then report("aim_fire", err) end
end

local function onHit(a, b, c, d)
    if State.dead then return end
    local ok, err = pcall(resultBody, true, a, b, c, d)
    if not ok then report("aim_hit", err) end
end

local function onMiss(a, b, c, d)
    if State.dead then return end
    local ok, err = pcall(resultBody, false, a, b, c, d)
    if not ok then report("aim_miss", err) end
end

local function updateLocal(now)
    local S = State
    local wasAlive, before = S.alive, S.hp
    Me.poll()
    if not Me.known then return end
    local hp = S.hp
    if wasAlive and before > 0 and hp < before - 0.5 then
        local lost = before - hp
        Stats.taken = Stats.taken + lost
        Stats.dirty = true
        if cfg.hurtlog then
            local left = math_floor(hp + 0.5)
            local text = "Took " .. math_floor(lost + 0.5) .. " damage"
            if left > 0 then text = text .. " | " .. left .. " hp left" end
            if S.ready and cfg.logs then Logs.push(text, C_BAD, now) end
            if cfg.conlog then log(text, 245, 104, 120) end
        end
        if S.ready and cfg.island and S.alive and hp <= 25 and before > 25 then Island.push("Low health", 3) end
    end
    if wasAlive and not S.alive and S.ready and cfg.island then Island.push("You died", 4) end
end

local function tickBody(now)
    Guard.tick = Guard.tick + 1
    if Guard.tick % 120 == 0 and not Guard.tripped then
        local bad = Guard.scan()
        if bad ~= nil then Guard.enforce(bad) end
    end
    if Guard.tripped then cfg.res = false end
    local S = State
    local tickN = nil
    if tickcount ~= nil then tickN = tickcount() end
    if type(tickN) ~= "number" then tickN = S.tickN + 1 end
    S.tickN = tickN

    -- The exploit layer reacts to damage and choke state, so local state has to
    -- be refreshed every tick while it is active.
    local reactiveAA = cfg.ares_on == true and cfg.ares_snap == true
    if tickN % (reactiveAA and 1 or 8) == 0 then
        S.stage = "local"
        updateLocal(now)
    end
    if tickN % 2 == 0 and not Off.keys then
        S.stage = "keys"
        Menu.pollKeys()
    end
    if not Off.motion then
        if cfg.aa or cfg.fl or cfg.airhc or cfg.steps or cfg.def_breaker
            or cfg.ares_on or cfg.asym_on or cfg.ext_on then
            S.stage = "motion"
            Rage.motion()
        elseif cfg.jump then
            S.stage = "motion"
            Rage.ground()
        end
    end
    if not Off.rage then
        S.stage = "rage"
        Rage.tick(now, tickN)
    end
    pcall(Config.Backtrack.tick)
    pcall(Resolver.syncEngine, not Off.resolver)
    local resolverOn = not Off.resolver
    if resolverOn and (cfg.res or cfg.lethal or cfg.crouch or cfg.adapthc or cfg.thud) then
        S.stage = "resolver"
        Resolver.tick(now, tickN)
    elseif Resolver.active then
        S.stage = "resolver"
        Resolver.releaseAll()
    end
    -- Apply after the resolver has refreshed enemy state and before AA.
    local okBoxes, boxError = pcall(Resolver.updateBoxes, cfg.res == true and not Off.resolver)
    if not okBoxes then
        Resolver.boxFaults = (Resolver.boxFaults or 0) + 1
        Resolver.lastBoxFault = tostring(boxError)
        if Resolver.boxFaults <= 3 then report("hitbox policy", boxError) end
    end
    if not Off.aa then
        S.stage = "aa"
        AA.tick(now, tickN)
    end
    if (cfg.jump or cfg.steps) and not Off.fx then
        S.stage = "fx"
        Fx.tick(now)
    end
    if Resolver.dirty and now >= (Resolver.saveAt or 0) then
        S.stage = "stats"
        Resolver.saveAt = now + 30
        Resolver.saveStats()
    end
end

local function onTick()
    local S = State
    if S.dead then return end
    local now = clock()
    if Clantag ~= nil then pcall(Clantag.poll, now) end
    if S.tickBusy and now - S.tickStart < 1 then return end
    S.tickBusy = true
    S.tickStart = now
    local ok, err = pcall(tickBody, now)
    S.tickBusy = false
    if not ok then
        local stage = S.stage
        if report(stage, err) then
            Off[stage] = true
            if stage == "resolver" then
                pcall(Resolver.releaseAll)
            elseif stage == "aa" then
                pcall(AA.release)
            elseif stage == "rage" then
                if Rage.aiPeekStop ~= nil then pcall(Rage.aiPeekStop) end
                pcall(Rage.release)
            end
            log(tostring(stage) .. " disabled after repeated errors", 245, 104, 120)
        end
    end
end

local function paintBody(dt, now)
    local S = State
    if type(dt) ~= "number" or dt <= 0 or dt > 1 then
        dt = now - (S.lastPaint or now)
        if dt <= 0 or dt > 1 then dt = 0.016 end
    end
    S.lastPaint = now
    S.frame = S.frame + 1

    S.paintStage = "anim"
    LastNow = now
    Anim.step(now)
    S.paintStage = "menu"
    if Menu.act ~= nil then
        local act = Menu.act
        Menu.act = nil
        runAction(act, now)
    end
    if Menu.dirty or now >= Menu.nextPoll then Menu.sync(now) end
    Chat.tick(now)
    if Intro.active then
        S.paintStage = "intro"
        if now - Intro.t0 > 8 then Intro.finish() else Intro.render(now) end
    end
    local menuNow = HUD.menu(now)
    if S.ready and not Off.drag then
        S.paintStage = "drag"
        if menuNow or Drag.active ~= nil then Drag.step(now) end
    end
    if not Off.watermark then
        S.paintStage = "watermark"
        Watermark.render(now, dt)
    end
    if (cfg.ind or cfg.arrows or cfg.xhair) and S.ready then HUD.poll(now) end
    if S.ready then
    end
    if not Off.indicators then
        S.paintStage = "indicators"
        Indicators.render(now)
    end
    if not Off.badge then
        S.paintStage = "badge"
        HUD.badge.render()
    end
    if not Off.arrows then
        S.paintStage = "arrows"
        Arrows.render()
        Cross.render(now)
    end
    if not Off.keybinds then
        S.paintStage = "keybinds"
        Binds.render(now)
    end
    if not Off.statistics then
        S.paintStage = "statistics"
        Board.render(now)
    end
    if not Off.targethud then
        S.paintStage = "targethud"
        TargetHud.render(now)
    end
    if not Off.logs then
        S.paintStage = "logs"
        Logs.render(now)
    end
    if not Off.damage then
        S.paintStage = "damage"
        DmgNum.render(now)
    end
    if not Off.island then
        S.paintStage = "island"
        Island.render(now)
    end
    if not Off.screen then
        S.paintStage = "screen"
        Screen.render(now)
    end
    if not Off.fx then
        S.paintStage = "fx"
        LastNow = now
        local okFx, errFx = pcall(Fx.render, now, dt)
        if not okFx then
            Off.fx = true
            local msg = "[phobia] effects: " .. tostring(errFx)
            Diag.lastMsg = msg
            local say = PhobiaSay or _log
            if type(say) == "function" then pcall(say, msg, 245, 104, 120) end
        elseif Fx.drawFails ~= nil and Fx.drawFails > 0 and Fx.warned ~= true then
            Fx.warned = true
            local say = PhobiaSay or _log
            if type(say) == "function" then
                pcall(say, "effects: the engine refused " .. tostring(Fx.drawFails)
                    .. " render3d draw calls (check the draw line in Diagnostics)", 245, 196, 92)
            end
        end
    end
    LastNow = now
end

local function onPaint(dt)
    local S = State
    if S.dead then return end
    local now = clock()
    if S.paintBusy and now - S.paintStart < 1 then return end
    S.paintBusy = true
    S.paintStart = now
    Gov.feed(dt, now)
    local ok, err = pcall(paintBody, dt, now)
    S.paintBusy = false
    if not ok then
        local stage = S.paintStage
        local disable = report(stage, err)
        if stage == "intro" then
            Intro.finish()
        elseif disable and stage ~= "anim" and stage ~= "menu" then
            Off[stage] = true
        end
    end
end

local function onShutdown()
    if State.dead then return end
    State.dead = true
    pcall(Resolver.releaseAll)
    pcall(Resolver.releaseBoxes)
    pcall(Resolver.restoreEngine)
    pcall(Config.Backtrack.stop)
    pcall(AA.release)
    if Rage.aiPeekStop ~= nil then pcall(Rage.aiPeekStop) end
    pcall(Rage.release)
    pcall(Sound.release)
    pcall(Screen.cleanup)
    pcall(Intro.cleanup)
    if HUD.gui ~= nil then pcall(function() HUD.gui:Destroy() end) end
    if r3d ~= nil and type(r3d.clear) == "function" then pcall(r3d.clear) end
    if Resolver.dirty then pcall(Resolver.saveStats) end
    pcall(Resolver.printStats)
end

pcall(function()
    local playerGui = LP:FindFirstChildOfClass("PlayerGui")
    if playerGui then
        local old = playerGui:FindFirstChild("PhobiaHUD")
        if old then old:Destroy() end
        old = playerGui:FindFirstChild("PhobiaIntro")
        if old then old:Destroy() end
    end
end)

applySettings()
Resolver.loadStats()
Me.handle()
if not Chat.canSay then
    log("chat features off: no chat member", 245, 196, 92)
end

do
    local ok, err = pcall(HUD.build)
    if not ok then report("hud", err) end
end
Intro.start()

client.set_event_callback("paint", onPaint)
if has(client, "set_event_callback") then
    pcall(client.set_event_callback, "round_start", function() pcall(Resolver.resetMemory) end)
end
client.set_event_callback("aim_fire", onFire)
client.set_event_callback("aim_hit", onHit)
client.set_event_callback("aim_miss", onMiss)
client.set_event_callback("shutdown", onShutdown)
events.on_tick(onTick)

API = { missing = {} }
log("loaded, " .. VERSION)
do
    local missing = API.missing
    if not has(movement, "get_speed") then missing[#missing + 1] = "movement.get_speed" end
    if not has(movement, "get_velocity") then missing[#missing + 1] = "movement.get_velocity" end
    if not has(movement, "predict_position") then missing[#missing + 1] = "movement.predict_position" end
    if not has(entity, "get_player_hitbox_position") and not has(entity, "get_hitbox") then
        missing[#missing + 1] = "entity.get_player_hitbox_position"
    end
    if not AA.ok then missing[#missing + 1] = "aa.override_*" end
    if not AA.canLag then missing[#missing + 1] = "aa.override_fake_lag" end
    if not Fx.canRing then missing[#missing + 1] = "render3d.ring" end
    if not has(sounds, "override_hitsound") then missing[#missing + 1] = "sounds" end
    if not has(database, "write") then missing[#missing + 1] = "database" end
    if not has(ui, "is_menu_open") then missing[#missing + 1] = "ui.is_menu_open" end
    if not has(rage, "override_hitboxes") then missing[#missing + 1] = "rage.override_hitboxes" end
    if not has(rage, "get_damage") then missing[#missing + 1] = "rage.get_damage" end
    if not has(aa, "override_pitch") then missing[#missing + 1] = "aa.override_pitch" end
    if not Rage.canHc then missing[#missing + 1] = "rage.override_hitchance" end
    if not Rage.canMd then missing[#missing + 1] = "rage.override_min_damage" end
    if #missing > 0 then
        log("optional API not found: " .. table_concat(missing, ", "), 245, 196, 92)
    end
end
Guard.seal(Resolver)
Guard.seal(Config)
do
    local bad = Guard.scan()
    if bad ~= nil then Guard.enforce(bad) end
end
Menu.build()
Menu.onChange = applySettings
Menu.sync(clock())
Menu.ready = true
end
