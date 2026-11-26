<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <title>Anvaya Legal | Practice Management</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
    <link
        href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap"
        rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root {
            --bg: #0b1220;
            --panel: #111c2d;
            --panel2: #162338;
            --line: #26354b;
            --gold: #c7a66a;
            --gold2: #e2c58c;
            --muted: #91a0b5;
            --text: #edf2f8;
            --green: #55c59a;
            --red: #f07878;
            --blue: #7aa9e8
        }

        * {
            box-sizing: border-box
        }

        body {
            margin: 0;
            background: var(--bg);
            color: var(--text);
            font-family: 'DM Sans', sans-serif;
            font-size: 14px
        }

        h1,
        h2,
        h3,
        h4,
        h5,
        .brand {
            font-family: Manrope, sans-serif
        }

        button,
        input,
        select,
        textarea {
            font: inherit
        }

        .login-wrap {
            min-height: 100vh;
            display: grid;
            place-items: center;
            padding: 30px;
            background: radial-gradient(ellipse at 18% 18%, #25334b 0, transparent 38%), radial-gradient(ellipse at 85% 85%, #3b3020 0, transparent 32%), var(--bg);
            position: relative;
            overflow: hidden
        }

        .login-wrap:before {
            content: "";
            position: absolute;
            width: 520px;
            height: 520px;
            border: 1px solid #c7a66a18;
            border-radius: 50%;
            left: -230px;
            bottom: -310px;
            box-shadow: 0 0 0 42px #c7a66a08, 0 0 0 90px #c7a66a05;
            pointer-events: none
        }

        .login-shell {
            width: min(1040px, 100%);
            display: grid;
            grid-template-columns: .92fr 1.08fr;
            overflow: hidden;
            border: 1px solid #39465a;
            border-radius: 25px;
            background: rgba(13, 22, 37, .96);
            box-shadow: 0 30px 100px #0009;
            position: relative;
            z-index: 1
        }

        .login-brand-panel {
            padding: 48px 42px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            background: linear-gradient(150deg, #111d31, #0b1423 78%);
            border-right: 1px solid var(--line);
            position: relative;
            overflow: hidden
        }

        .login-brand-panel:after {
            content: "";
            position: absolute;
            width: 360px;
            height: 360px;
            border: 1px solid #c7a66a20;
            border-radius: 50%;
            right: -220px;
            bottom: -190px;
            box-shadow: 0 0 0 34px #c7a66a08, 0 0 0 72px #c7a66a05
        }

        .login-wordmark {
            width: min(100%, 430px);
            height: auto;
            max-height: 120px;
            object-fit: contain;
            object-position: left center;
            position: relative;
            z-index: 1
        }

        .login-brand-copy {
            position: relative;
            z-index: 1;
            margin-top: 55px
        }

        .login-brand-copy h1 {
            font: 700 clamp(25px, 3vw, 37px)/1.18 Manrope;
            margin: 0 0 16px;
            letter-spacing: -.04em
        }

        .login-brand-copy p {
            color: #9eacc0;
            line-height: 1.8;
            max-width: 360px;
            margin: 0
        }

        .login-brand-foot {
            position: relative;
            z-index: 1;
            color: #8292a8;
            font-size: 10px;
            letter-spacing: .15em;
            text-transform: uppercase;
            margin-top: 55px
        }

        .login-card {
            width: 100%;
            background: transparent;
            border: 0;
            border-radius: 0;
            padding: 48px 46px;
            box-shadow: none
        }

        .login-card .brand-mark {
            display: none
        }

        .login-card .brand {
            font-weight: 800;
            letter-spacing: .12em;
            font-size: 15px
        }

        .subbrand {
            color: var(--muted);
            font-size: 10px;
            letter-spacing: .24em;
            text-transform: uppercase
        }

        .brand-mark {
            width: 46px;
            height: 46px;
            border: 1px solid #9f8957;
            color: var(--gold2);
            display: grid;
            place-items: center;
            border-radius: 12px;
            font: 800 20px Manrope;
            letter-spacing: -2px;
            background: #0b1423 url('data:image/png;base64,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') center/contain no-repeat
        }

        .sidebar .brand-mark {
            width: 42px;
            height: 42px;
            border: 0;
            background-color: transparent;
            border-radius: 0
        }

        .sidebar .brand {
            letter-spacing: .1em
        }

        @media(max-width:760px) {
            .login-shell {
                grid-template-columns: 1fr;
                max-width: 520px
            }

            .login-brand-panel {
                padding: 28px 28px 22px;
                border-right: 0;
                border-bottom: 1px solid var(--line)
            }

            .login-wordmark {
                width: min(100%, 320px);
                max-height: 84px
            }

            .login-brand-copy {
                margin-top: 24px
            }

            .login-brand-copy h1 {
                font-size: 24px
            }

            .login-brand-copy p {
                font-size: 12px
            }

            .login-brand-foot {
                margin-top: 22px
            }

            .login-card {
                padding: 30px 28px
            }
        }

        @media(max-width:560px) {
            .login-wrap {
                padding: 14px
            }

            .login-brand-panel {
                padding: 23px 22px 18px
            }

            .login-card {
                padding: 25px 22px
            }

            .login-brand-copy {
                margin-top: 18px
            }

            .login-brand-foot {
                font-size: 9px
            }
        }

        .form-control,
        .form-select {
            background: #0d1726;
            border: 1px solid var(--line);
            color: var(--text);
            border-radius: 9px;
            padding: 10px 12px
        }

        .form-control:focus,
        .form-select:focus {
            background: #0d1726;
            color: white;
            border-color: var(--gold);
            box-shadow: 0 0 0 .2rem #c7a66a22
        }

        .form-control::placeholder {
            color: #687a91
        }

        .btn-gold {
            background: linear-gradient(135deg, var(--gold2), var(--gold));
            color: #111827;
            border: 0;
            font-weight: 700;
            border-radius: 9px;
            padding: 10px 16px
        }

        .btn-gold:hover {
            filter: brightness(1.08);
            color: #111
        }

        .btn-outline-gold {
            border: 1px solid #947c51;
            color: var(--gold2);
            border-radius: 9px
        }

        .btn-outline-gold:hover {
            background: #c7a66a18;
            color: white
        }

        .demo-user {
            border: 1px solid var(--line);
            border-radius: 10px;
            padding: 10px 12px;
            cursor: pointer;
            transition: .2s
        }

        .demo-user:hover {
            border-color: var(--gold);
            background: #c7a66a0d
        }

        .demo-user small {
            color: var(--muted)
        }

        .app {
            display: none;
            min-height: 100vh
        }

        .sidebar {
            width: 250px;
            position: fixed;
            inset: 0 auto 0 0;
            background: #0e1828;
            border-right: 1px solid var(--line);
            padding: 22px 15px;
            z-index: 20;
            display: flex;
            flex-direction: column
        }

        .side-nav {
            margin-top: 30px;
            overflow: auto
        }

        .nav-label {
            font-size: 10px;
            letter-spacing: .16em;
            color: #65758c;
            text-transform: uppercase;
            padding: 15px 12px 8px
        }

        .side-link {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 11px 12px;
            border-radius: 9px;
            color: #aab7c8;
            text-decoration: none;
            margin: 2px 0;
            cursor: pointer;
            transition: .2s
        }

        .side-link i {
            font-size: 17px;
            width: 20px
        }

        .side-link:hover,
        .side-link.active {
            background: #c7a66a18;
            color: var(--gold2)
        }

        .side-link.active {
            box-shadow: inset 2px 0 var(--gold)
        }

        .main {
            margin-left: 250px;
            min-height: 100vh
        }

        .topbar {
            height: 76px;
            border-bottom: 1px solid var(--line);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 32px;
            background: #0b1220ee;
            position: sticky;
            top: 0;
            z-index: 10;
            backdrop-filter: blur(16px)
        }

        .content {
            padding: 30px 32px 50px;
            max-width: 1600px;
            margin: auto
        }

        .page-title {
            font-size: 24px;
            font-weight: 800;
            margin: 0
        }

        .eyebrow {
            font-size: 10px;
            letter-spacing: .18em;
            color: var(--gold);
            text-transform: uppercase
        }

        .muted {
            color: var(--muted)
        }

        .panel,
        .stat-card {
            background: linear-gradient(145deg, #142136, #101a2a);
            border: 1px solid var(--line);
            border-radius: 14px
        }

        .panel {
            padding: 20px
        }

        .stat-card {
            padding: 18px;
            min-height: 128px;
            position: relative;
            overflow: hidden
        }

        .stat-card:after {
            content: "";
            position: absolute;
            width: 90px;
            height: 90px;
            border-radius: 50%;
            right: -28px;
            top: -28px;
            background: #c7a66a0b
        }

        .stat-label {
            color: var(--muted);
            font-size: 12px
        }

        .stat-value {
            font: 800 26px Manrope;
            margin: 9px 0 4px
        }

        .stat-icon {
            width: 36px;
            height: 36px;
            display: grid;
            place-items: center;
            border-radius: 10px;
            background: #c7a66a18;
            color: var(--gold2);
            font-size: 17px
        }

        .trend {
            font-size: 11px;
            color: var(--green)
        }

        .section-head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px
        }

        .section-head h5 {
            font-weight: 700;
            font-size: 15px;
            margin: 0
        }

        .table {
            --bs-table-bg: transparent;
            --bs-table-color: var(--text);
            --bs-table-border-color: var(--line);
            font-size: 12px;
            vertical-align: middle
        }

        .table thead th {
            color: #8292a8;
            font-size: 10px;
            letter-spacing: .1em;
            text-transform: uppercase;
            font-weight: 600;
            border-bottom-width: 1px;
            white-space: nowrap
        }

        .table td {
            padding: 13px 9px
        }

        .table tbody tr:hover {
            background: #ffffff06
        }

        .pill {
            display: inline-flex;
            padding: 4px 9px;
            border-radius: 20px;
            font-size: 10px;
            font-weight: 700;
            background: #ffffff0d;
            color: #c1ccda
        }

        .pill.green {
            background: #55c59a18;
            color: #6bd5aa
        }

        .pill.red {
            background: #f0787818;
            color: #ff9292
        }

        .pill.gold {
            background: #c7a66a1b;
            color: var(--gold2)
        }

        .pill.blue {
            background: #7aa9e81b;
            color: #9bc2f4
        }

        .action-btn {
            border: 1px solid var(--line);
            background: #142136;
            color: #bdc9d8;
            border-radius: 8px;
            padding: 7px 10px
        }

        .action-btn:hover {
            border-color: var(--gold);
            color: var(--gold2)
        }

        .alert-row {
            display: flex;
            gap: 12px;
            padding: 12px 0;
            border-bottom: 1px solid var(--line)
        }

        .alert-row:last-child {
            border: 0
        }

        .alert-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            margin-top: 6px;
            background: var(--red);
            flex: none
        }

        .alert-dot.gold {
            background: var(--gold)
        }

        .alert-dot.blue {
            background: var(--blue)
        }

        .modal-content {
            background: #111c2d;
            color: var(--text);
            border: 1px solid var(--line);
            border-radius: 15px
        }

        .modal-header,
        .modal-footer {
            border-color: var(--line)
        }

        .btn-close {
            filter: invert(1)
        }

        .form-label {
            color: #aab7c8;
            font-size: 12px;
            margin-bottom: 6px
        }

        .empty {
            padding: 30px;
            text-align: center;
            color: var(--muted)
        }

        .chart-wrap {
            height: 250px
        }

        .searchbox {
            max-width: 290px
        }

        .toast-container {
            z-index: 2000
        }

        .toast {
            background: #1b2b40;
            color: white;
            border: 1px solid var(--line)
        }

        @media(max-width:900px) {
            .sidebar {
                width: 70px;
                padding: 18px 9px
            }

            .sidebar .brand-text,
            .sidebar .nav-label,
            .sidebar .side-link span,
            .sidebar .side-foot-text {
                display: none
            }

            .sidebar .brand-mark {
                margin: auto
            }

            .side-link {
                justify-content: center;
                padding: 12px 5px
            }

            .main {
                margin-left: 70px
            }

            .content {
                padding: 22px 16px
            }

            .topbar {
                padding: 0 16px
            }
        }

        @media(max-width:560px) {
            .topbar {
                height: 65px
            }

            .topbar .searchbox {
                display: none
            }

            .page-title {
                font-size: 20px
            }

            .content {
                padding: 18px 12px
            }

            .stat-value {
                font-size: 22px
            }

            .login-card {
                padding: 24px
            }
        }
    </style>
</head>

<body>
    <div id="loginScreen" class="login-wrap">
        <div class="login-shell">
            <section class="login-brand-panel">
                <div><img class="login-wordmark"
                        src="data:image/png;base64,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"
                        alt="Anvaya Legal"></div>
                <div class="login-brand-copy">
                    <div class="eyebrow mb-3">LEGAL PRACTICE MANAGEMENT</div>
                    <h1>Clarity in counsel.<br>Confidence in every matter.</h1>
                    <p>A unified workspace for managing clients, matters, team activity and the business of law — with
                        care,
                        precision and accountability.</p>
                </div>
                <div class="login-brand-foot">CONFIDENTIAL • ANVAYA LEGAL</div>
            </section>
            <div class="login-card">
                <div class="eyebrow mb-2">SECURE WORKSPACE</div>
                <h2 class="mb-2" style="font-weight:800">Welcome back.</h2>
                <p class="muted mb-4">Sign in to access your firm's workspace.</p>
                <form id="loginForm"><label class="form-label">Select account</label><select id="loginUser"
                        class="form-select mb-3">
                        <option value="ashok">Mr. Ashok Kamble · Managing Partner</option>
                        <option value="trisha">Ms. Trisha Kulkarni · Senior Partner</option>
                        <option value="himanshu">Mr. Himanshu Shah · Partner</option>
                        <option value="employee">Employee Workspace · Restricted</option>
                    </select>
                    <label class="form-label">Password</label><input id="loginPass" class="form-control mb-3"
                        type="password" placeholder="Enter password" required>
                    <div id="loginError" class="text-danger small mb-3"></div><button class="btn btn-gold w-100"
                        type="submit">Sign in securely <i class="bi bi-arrow-right ms-2"></i></button>
                </form>

                <p class="muted text-center mt-4 mb-0" style="font-size:10px">PRACTICE MANAGEMENT SUITE · DEMONSTRATION
                    BUILD
                </p>
            </div>
        </div>
    </div>
    <div id="app" class="app">
        <aside class="sidebar">
            <div class="d-flex align-items-center gap-2 px-2">
                <div class="brand-mark" aria-label="Anvaya Legal emblem"></div>
                <div class="brand-text">
                    <div class="brand">ANVAYA LEGAL</div>
                    <div class="subbrand">Legal workspace</div>
                </div>
            </div>
            <nav class="side-nav">
                <div class="nav-label">Workspace</div>
                <a class="side-link active" data-page="dashboard"><i
                        class="bi bi-grid-1x2"></i><span>Overview</span></a>
                <a class="side-link" data-page="clients"><i class="bi bi-people"></i><span>Clients</span></a>
                <a class="side-link" data-page="matters"><i class="bi bi-briefcase"></i><span>Matters & Cases</span></a>
                <a class="side-link" data-page="tasks"><i class="bi bi-check2-square"></i><span>Tasks &
                        Deadlines</span></a>
                <a class="side-link" data-page="worktracker"><i class="bi bi-stopwatch"></i><span>Live Work
                        Tracker</span></a>
                <div class="nav-label owner-only">Finance</div>
                <a class="side-link owner-only" data-page="finance"><i class="bi bi-wallet2"></i><span>Finance &
                        Payments</span></a>
                <a class="side-link owner-only" data-page="reports"><i class="bi bi-graph-up-arrow"></i><span>Reports &
                        Analytics</span></a>
                <div class="nav-label">Administration</div>
                <a class="side-link" data-page="documents"><i class="bi bi-folder2-open"></i><span>Document
                        Register</span></a>
                <a class="side-link owner-only" data-page="team"><i class="bi bi-person-gear"></i><span>Team &
                        Access</span></a>
                <a class="side-link owner-only" data-page="activity"><i class="bi bi-clock-history"></i><span>Activity
                        Log</span></a>
            </nav>
            <div class="mt-auto px-2 pt-3 border-top" style="border-color:var(--line)!important">
                <div class="d-flex align-items-center gap-2">
                    <div class="brand-mark" style="width:34px;height:34px;font-size:14px" id="userInitial">A</div>
                    <div class="side-foot-text flex-grow-1"><b id="sideUser">Partner</b>
                        <div class="muted" style="font-size:10px" id="sideRole">Owner</div>
                    </div><button class="action-btn" onclick="logout()" title="Sign out"><i
                            class="bi bi-box-arrow-right"></i></button>
                </div>
            </div>
        </aside>
        <main class="main">
            <header class="topbar">
                <div>
                    <div class="eyebrow" id="todayLabel">FIRM MANAGEMENT</div>
                    <h1 class="page-title" id="pageHeading">Overview</h1>
                </div>
                <div class="d-flex align-items-center gap-3">
                    <div class="input-group searchbox"><span class="input-group-text"
                            style="background:#142136;border-color:var(--line);color:var(--muted)"><i
                                class="bi bi-search"></i></span><input id="globalSearch" class="form-control"
                            placeholder="Search clients, matters..."></div><button class="action-btn position-relative"
                        onclick="showAlerts()"><i class="bi bi-bell"></i><span id="alertCount"
                            class="position-absolute top-0 start-100 translate-middle badge rounded-pill bg-danger">0</span></button>
                    <div class="text-end d-none d-sm-block"><b id="topUser">Partner</b>
                        <div class="muted" style="font-size:10px" id="topRole">Owner workspace</div>
                    </div>
                </div>
            </header>
            <div class="content" id="pageContent"></div>
        </main>
    </div>
    <div class="modal fade" id="recordModal" tabindex="-1">
        <div class="modal-dialog modal-lg modal-dialog-centered modal-dialog-scrollable">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="modalTitle">Add record</h5><button class="btn-close"
                        data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body" id="modalBody"></div>
                <div class="modal-footer"><button class="btn btn-outline-gold"
                        data-bs-dismiss="modal">Cancel</button><button class="btn btn-gold" id="modalSave">Save
                        record</button></div>
            </div>
        </div>
    </div>
    <div class="toast-container position-fixed bottom-0 end-0 p-3" id="toastArea"></div>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        const USERS = { ashok: { name: 'Mr. Ashok Kamble', role: 'Managing Partner', owner: true }, trisha: { name: 'Ms. Trisha Kulkarni', role: 'Senior Partner', owner: true }, himanshu: { name: 'Mr. Himanshu Shah', role: 'Partner', owner: true }, employee: { name: 'Employee Workspace', role: 'Associate / Employee', owner: false } };
        const $ = s => document.querySelector(s), money = n => '₹' + Number(n || 0).toLocaleString('en-IN', { maximumFractionDigits: 0 }), today = () => new Date().toISOString().slice(0, 10), uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 6);
        let currentUser = null, currentUserKey = null, currentPage = 'dashboard', chart = null, modalAction = null, workTicker = null;
        const seed = {
            clients: [{ id: 'c1', name: 'Aarav Infrastructure Pvt. Ltd.', contact: 'Raj Mehta', email: 'legal@aaravinfra.in', phone: '+91 98200 11001', type: 'Corporate', city: 'Mumbai', partner: 'ashok', notes: 'Construction finance advisory', created: today() }, { id: 'c2', name: 'Meridian Finance Limited', contact: 'Neha Shah', email: 'neha@meridianfin.in', phone: '+91 98200 22002', type: 'Institutional', city: 'Mumbai', partner: 'trisha', notes: 'Banking and finance', created: today() }, { id: 'c3', name: 'Westbridge Developers LLP', contact: 'Amit Rao', email: 'amit@westbridge.in', phone: '+91 98200 33003', type: 'Corporate', city: 'Delhi', partner: 'himanshu', notes: 'Real estate due diligence', created: today() }],
            matters: [{ id: 'm1', number: 'AL/RE/2026/014', title: 'Land Title Due Diligence – Andheri', clientId: 'c1', area: 'Real Estate', partner: 'ashok', status: 'In Progress', due: today(), description: 'Title search and diligence' }, { id: 'm2', number: 'AL/BF/2026/009', title: 'Structured Finance Documentation', clientId: 'c2', area: 'Banking & Finance', partner: 'trisha', status: 'Under Review', due: today(), description: 'Facility and security documents' }, { id: 'm3', number: 'AL/PF/2026/006', title: 'EPC Contract Advisory', clientId: 'c3', area: 'Project Finance', partner: 'himanshu', status: 'Open', due: today(), description: 'Review EPC contract' }],
            payments: [{ id: 'p1', invoice: 'INV-2026-041', clientId: 'c1', matterId: 'm1', amount: 85000, paid: 25000, date: today(), due: new Date(Date.now() - 2 * 86400000).toISOString().slice(0, 10), status: 'Part-paid', description: 'Professional fees – tranche 1' }, { id: 'p2', invoice: 'INV-2026-042', clientId: 'c2', matterId: 'm2', amount: 125000, paid: 125000, date: today(), due: today(), status: 'Paid', description: 'Banking documentation fees' }, { id: 'p3', invoice: 'INV-2026-043', clientId: 'c3', matterId: 'm3', amount: 60000, paid: 0, date: today(), due: new Date(Date.now() + 10 * 86400000).toISOString().slice(0, 10), status: 'Pending', description: 'Legal advisory retainer' }],
            tasks: [{ id: 't1', title: 'Review title search report', matterId: 'm1', assignee: 'Employee Workspace', priority: 'High', due: today(), status: 'In Progress' }, { id: 't2', title: 'Prepare facility agreement mark-up', matterId: 'm2', assignee: 'Employee Workspace', priority: 'Medium', due: today(), status: 'Pending' }, { id: 't3', title: 'Client call – document checklist', matterId: 'm3', assignee: 'Employee Workspace', priority: 'High', due: today(), status: 'Pending' }],
            expenses: [{ id: 'e1', description: 'Court / registry search', category: 'Matter expense', amount: 4500, date: today(), matterId: 'm1' }], docs: [], activity: []
        };
        let db; try { db = JSON.parse(localStorage.getItem('anvayaDB')) || seed } catch (e) { db = seed }
        if (!Array.isArray(db.workSessions)) db.workSessions = [];
        function persist() { localStorage.setItem('anvayaDB', JSON.stringify(db)) }
        function log(action, detail) { db.activity.unshift({ id: uid(), user: currentUser?.name || 'System', action, detail, date: new Date().toISOString() }); db.activity = db.activity.slice(0, 300); persist() }
        function toast(msg) { let el = document.createElement('div'); el.className = 'toast show mb-2'; el.innerHTML = `<div class="d-flex align-items-center"><div class="toast-body"><i class="bi bi-check-circle text-success me-2"></i>${esc(msg)}</div><button class="btn-close me-2" onclick="this.parentElement.parentElement.remove()"></button></div>`; $('#toastArea').append(el); setTimeout(() => el.remove(), 3200) }
        function esc(v = '') { return String(v).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c])) }
        function clientName(id) { return db.clients.find(x => x.id === id)?.name || 'Unknown client' }
        function matterName(id) { const m = db.matters.find(x => x.id === id); return m ? m.number + ' · ' + m.title : '—' }
        function login(id) { currentUser = USERS[id]; currentUserKey = id; $('#loginScreen').style.display = 'none'; $('#app').style.display = 'block'; $('#sideUser').textContent = currentUser.name; $('#topUser').textContent = currentUser.name; $('#sideRole').textContent = currentUser.role; $('#topRole').textContent = currentUser.role; $('#userInitial').textContent = currentUser.name.split(' ').filter(Boolean).map(x => x[0]).slice(-2).join(''); document.querySelectorAll('.owner-only').forEach(x => x.style.display = currentUser.owner ? '' : 'none'); $('#todayLabel').textContent = new Date().toLocaleDateString('en-IN', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' }).toUpperCase(); log('Signed in', currentUser.role); render(); updateAlertCount() }
        function quickLogin(id) { $('#loginUser').value = id; $('#loginPass').value = 'demo123'; login(id) }
        $('#loginForm').addEventListener('submit', e => { e.preventDefault(); if ($('#loginPass').value !== 'anvaya123') { $('#loginError').textContent = 'Incorrect password. Please enter Valid Password.'; return } login($('#loginUser').value) });
        function logout() { log('Signed out', 'Session ended'); currentUser = null; currentUserKey = null; if (workTicker) { clearInterval(workTicker); workTicker = null } $('#app').style.display = 'none'; $('#loginScreen').style.display = 'grid'; $('#loginPass').value = '' }
        document.querySelectorAll('.side-link').forEach(a => a.addEventListener('click', () => navigate(a.dataset.page)));
        function navigate(p) { if (!currentUser.owner && ['finance', 'reports', 'team', 'activity'].includes(p)) { toast('This section is restricted to partners.'); return } currentPage = p; document.querySelectorAll('.side-link').forEach(a => a.classList.toggle('active', a.dataset.page === p)); render() }
        function heading(t, sub = '') { return `<div class="d-flex justify-content-between align-items-end flex-wrap gap-2 mb-4"><div><div class="eyebrow mb-1">${sub || 'ANVAYA LEGAL'}</div><h2 class="page-title">${t}</h2></div></div>` }
        function stat(label, value, icon, foot = '', color = '') { return `<div class="col-6 col-xl-3"><div class="stat-card"><div class="d-flex justify-content-between"><div class="stat-label">${label}</div><div class="stat-icon">${icon}</div></div><div class="stat-value">${value}</div><div class="muted" style="font-size:11px">${foot}</div></div></div>` }
        function panel(title, body, action = '') { return `<div class="panel h-100"><div class="section-head"><h5>${title}</h5>${action}</div>${body}</div>` }
        function button(label, fn, icon = 'plus') { return `<button class="btn btn-gold btn-sm" onclick="${fn}"><i class="bi bi-${icon} me-1"></i>${label}</button>` }
        function render() { if (!currentUser) return; const root = $('#pageContent'); const pages = { dashboard: dashboardPage, clients: clientsPage, matters: mattersPage, tasks: tasksPage, worktracker: workTrackerPage, finance: financePage, reports: reportsPage, documents: documentsPage, team: teamPage, activity: activityPage }; root.innerHTML = (pages[currentPage] || dashboardPage)(); $('#pageHeading').textContent = ({ dashboard: 'Overview', clients: 'Client directory', matters: 'Matters & cases', tasks: 'Tasks & deadlines', finance: 'Finance & payments', reports: 'Reports & analytics', documents: 'Document register', team: 'Team & access', activity: 'Activity log', worktracker: 'Live work tracker' })[currentPage]; if (currentPage === 'dashboard' || currentPage === 'reports') drawChart(); if (workTicker) { clearInterval(workTicker); workTicker = null } if (currentPage === 'worktracker') startWorkTicker(); updateAlertCount() }
        function paymentDue(p) { return Math.max(0, Number(p.amount) - Number(p.paid || 0)) }
        function overdue(p) { return paymentDue(p) > 0 && p.due && p.due < today() }
        function alerts() { let a = []; db.payments.filter(p => paymentDue(p) > 0).forEach(p => { let days = Math.floor((new Date(today()) - new Date(p.date)) / 86400000); if (days >= 10 || overdue(p)) a.push({ kind: 'Payment', title: `${clientName(p.clientId)} · ${p.invoice}`, detail: `${money(paymentDue(p))} outstanding · ${overdue(p) ? 'Overdue' : '10-day follow-up due'}`, urgent: overdue(p) }) }); db.tasks.filter(t => t.due && t.due <= today() && t.status !== 'Completed').forEach(t => a.push({ kind: 'Task', title: t.title, detail: `Due ${t.due} · ${t.status}`, urgent: t.due < today() })); return a }
        function updateAlertCount() { let n = alerts().length; $('#alertCount').textContent = n }
        function showAlerts() { let a = alerts(); openModal('Alerts & follow-ups', a.length ? a.map(x => `<div class="alert-row"><span class="alert-dot ${x.urgent ? '' : 'gold'}"></span><div><b>${esc(x.title)}</b><div class="muted">${esc(x.detail)}</div><small class="eyebrow">${x.kind}</small></div></div>`).join('') : '<div class="empty">You are all caught up. No active alerts.</div>', null) }
        function dashboardPage() {
            let billed = db.payments.reduce((s, p) => s + Number(p.amount), 0), collected = db.payments.reduce((s, p) => s + Number(p.paid || 0), 0), out = db.payments.reduce((s, p) => s + paymentDue(p), 0), exp = db.expenses.reduce((s, x) => s + Number(x.amount), 0), a = alerts(); let visibleMatters = currentUser.owner ? db.matters : db.matters.filter(m => m.partner === 'employee' || db.tasks.some(t => t.matterId === m.id && t.assignee === currentUser.name)); return `${heading('Welcome to Anvaya Legal', 'FIRM SNAPSHOT')}<div class="row g-3 mb-4">${stat('Active clients', db.clients.length, '<i class="bi bi-people"></i>', 'Across all relationships')}${stat('Open matters', db.matters.filter(m => m.status !== 'Closed').length, '<i class="bi bi-briefcase"></i>', 'Matters in progress')}${stat('Outstanding fees', currentUser.owner ? money(out) : 'Restricted', '<i class="bi bi-wallet2"></i>', 'Pending client collections')}${stat('Tasks requiring attention', db.tasks.filter(t => t.status !== 'Completed').length, '<i class="bi bi-list-check"></i>', 'Open assignments')}</div>
<div class="row g-3 mb-4"><div class="col-xl-8">${panel('Revenue overview', '<div class="chart-wrap"><canvas id="mainChart"></canvas></div>')}</div><div class="col-xl-4">${panel('Priority alerts', a.length ? a.slice(0, 5).map(x => `<div class="alert-row"><span class="alert-dot ${x.urgent ? '' : 'gold'}"></span><div><b>${esc(x.title)}</b><div class="muted">${esc(x.detail)}</div></div></div>`).join('') : '<div class="empty">No urgent alerts right now.</div>', '<a class="muted small" href="#" onclick="showAlerts();return false">View all</a>')}</div></div>
<div class="row g-3"><div class="col-xl-7">${panel('Recent matters', `<div class="table-responsive"><table class="table"><thead><tr><th>Matter</th><th>Client</th><th>Practice</th><th>Status</th></tr></thead><tbody>${visibleMatters.slice(0, 5).map(m => `<tr><td><b>${esc(m.number)}</b><div class="muted">${esc(m.title)}</div></td><td>${esc(clientName(m.clientId))}</td><td>${esc(m.area)}</td><td>${statusPill(m.status)}</td></tr>`).join('')}</tbody></table></div>`)}</div><div class="col-xl-5">${panel('Quick actions', `<div class="d-grid gap-2">${button('Add new client', "openForm('client')", 'person-plus')}<button class="btn btn-outline-gold" onclick="openForm('matter')"><i class="bi bi-briefcase me-2"></i>Create matter</button><button class="btn btn-outline-gold" onclick="openForm('task')"><i class="bi bi-check2-square me-2"></i>Assign task</button>${currentUser.owner ? "<button class=\"btn btn-outline-gold\" onclick=\"openForm(\'payment\')\"><i class=\"bi bi-receipt me-2\"></i>Record invoice / payment</button>" : ""}</div>`)}</div></div>`
        }
        function greeting() { let h = new Date().getHours(); return h < 12 ? 'morning' : h < 17 ? 'afternoon' : 'evening' }
        function statusPill(s) { let c = s === 'Paid' || s === 'Completed' || s === 'Closed' ? 'green' : s === 'Overdue' || s === 'Pending' ? 'red' : s === 'In Progress' ? 'blue' : 'gold'; return `<span class="pill ${c}">${esc(s)}</span>` }
        function visibleMatters() { return currentUser.owner ? db.matters : db.matters.filter(m => db.tasks.some(t => t.matterId === m.id && t.assignee === currentUser.name)) }
        function visibleClients() { return currentUser.owner ? db.clients : db.clients.filter(c => visibleMatters().some(m => m.clientId === c.id)) }
        function clientsPage() { let rows = visibleClients().map(c => `<tr><td><b>${esc(c.name)}</b><div class="muted">${esc(c.type)} · ${esc(c.city)}</div></td><td>${esc(c.contact)}</td><td>${esc(c.email)}<div class="muted">${esc(c.phone)}</div></td><td>${USERS[c.partner]?.name || '—'}</td><td>${db.matters.filter(m => m.clientId === c.id).length}</td><td><button class="action-btn" onclick="viewClient('${c.id}')"><i class="bi bi-eye"></i></button> <button class="action-btn" onclick="editRecord('client','${c.id}')"><i class="bi bi-pencil"></i></button></td></tr>`).join(''); return `${heading('Client directory', 'RELATIONSHIP MANAGEMENT')}<div class="panel"><div class="section-head"><h5>All clients <span class="muted">(${visibleClients().length})</span></h5><div class="d-flex gap-2">${button('Add client', "openForm('client')", 'person-plus')}<button class="btn btn-outline-gold btn-sm" onclick="exportCSV('clients')"><i class="bi bi-download me-1"></i>Export</button></div></div><div class="table-responsive"><table class="table"><thead><tr><th>Client / organisation</th><th>Contact person</th><th>Contact details</th><th>Relationship partner</th><th>Matters</th><th>Actions</th></tr></thead><tbody>${rows || '<tr><td colspan="6" class="empty">No clients yet. Add your first client.</td></tr>'}</tbody></table></div></div>` }
        function mattersPage() { let rows = visibleMatters().map(m => `<tr><td><b>${esc(m.number)}</b><div class="muted">${esc(m.title)}</div></td><td>${esc(clientName(m.clientId))}</td><td>${esc(m.companyName || '—')}</td><td>${esc(m.area)}</td><td>${USERS[m.partner]?.name || '—'}</td><td>${USERS[m.effortsBy]?.name || m.effortsBy || '—'}</td><td>${esc(m.due || '—')}</td><td>${statusPill(m.status)}</td><td><button class="action-btn" onclick="viewMatter('${m.id}')"><i class="bi bi-eye"></i></button> <button class="action-btn" onclick="editRecord('matter','${m.id}')"><i class="bi bi-pencil"></i></button></td></tr>`).join(''); return `${heading('Matters & cases', 'LEGAL WORK MANAGEMENT')}<div class="panel"><div class="section-head"><h5>Matter register (${db.matters.length})</h5><div class="d-flex gap-2">${button('New matter', "openForm('matter')", 'plus')}<button class="btn btn-outline-gold btn-sm" onclick="exportCSV('matters')">Export</button></div></div><div class="table-responsive"><table class="table"><thead><tr><th>Matter reference</th><th>Client</th><th>Corporate / company</th><th>Practice area</th><th>Responsible partner</th><th>Matters efforts by</th><th>Next deadline</th><th>Status</th><th>Actions</th></tr></thead><tbody>${rows || '<tr><td colspan="9" class="empty">No matters added.</td></tr>'}</tbody></table></div></div>` }
        function tasksPage() { let rows = (currentUser.owner ? db.tasks : db.tasks.filter(t => t.assignee === currentUser.name)).map(t => `<tr><td><b>${esc(t.title)}</b><div class="muted">${esc(matterName(t.matterId))}</div></td><td>${esc(t.assignee)}</td><td>${statusPill(t.priority)}</td><td>${esc(t.due || '—')}</td><td>${statusPill(t.status)}</td><td><button class="action-btn" onclick="toggleTask('${t.id}')"><i class="bi bi-check2"></i></button> <button class="action-btn" onclick="editRecord('task','${t.id}')"><i class="bi bi-pencil"></i></button></td></tr>`).join(''); return `${heading('Tasks & deadlines', 'TEAM PRODUCTIVITY')}<div class="panel"><div class="section-head"><h5>Assignment tracker (${db.tasks.length})</h5>${button('Assign task', "openForm('task')", 'plus')}</div><div class="table-responsive"><table class="table"><thead><tr><th>Task / matter</th><th>Assigned to</th><th>Priority</th><th>Due date</th><th>Status</th><th>Update</th></tr></thead><tbody>${rows || '<tr><td colspan="6" class="empty">No tasks yet.</td></tr>'}</tbody></table></div></div>` }
        function financePage() { let total = db.payments.reduce((s, p) => s + Number(p.amount), 0), paid = db.payments.reduce((s, p) => s + Number(p.paid || 0), 0), due = total - paid; let rows = db.payments.map(p => `<tr><td><b>${esc(p.invoice)}</b><div class="muted">${esc(p.description)}</div></td><td>${esc(clientName(p.clientId))}</td><td>${esc((db.matters.find(m => m.id === p.matterId)?.number || p.matterNumber || '—') + ((db.matters.find(m => m.id === p.matterId)?.title || p.matterTitle) ? ' · ' + (db.matters.find(m => m.id === p.matterId)?.title || p.matterTitle) : ''))}</td><td>${money(p.amount)}</td><td>${money(p.paid)}</td><td><b>${money(paymentDue(p))}</b></td><td>${esc(p.due || '—')}</td><td>${statusPill(overdue(p) ? 'Overdue' : paymentDue(p) === 0 ? 'Paid' : p.status)}</td><td><button class="action-btn" onclick="receivePayment('${p.id}')"><i class="bi bi-cash-coin"></i></button> <button class="action-btn" onclick="editRecord('payment','${p.id}')"><i class="bi bi-pencil"></i></button></td></tr>`).join(''); let ex = db.expenses.reduce((s, x) => s + Number(x.amount), 0); return `${heading('Finance & payments', 'FIRM FINANCIAL CONTROL')}<div class="row g-3 mb-4">${stat('Total invoiced', money(total), ' <i class="bi bi-receipt"></i>', 'Recorded invoices')}${stat('Payment received', money(paid), '<i class="bi bi-check-circle"></i>', 'Payments received')}${stat('Outstanding', money(due), '<i class="bi bi-hourglass-split"></i>', 'Pending collections')}${stat('Recorded expenses', money(ex), '<i class="bi bi-credit-card"></i>', 'Business expenses')}</div><div class="panel mb-4"><div class="section-head"><h5>Invoice & collection register</h5><div class="d-flex gap-2">${button('Add invoice', "openForm('payment')", 'plus')}<button class="btn btn-outline-gold btn-sm" onclick="exportCSV('payments')">Export</button></div></div><div class="table-responsive"><table class="table"><thead><tr><th>Invoice</th><th>Client</th><th>Matter number / name</th><th>Invoiced</th><th>Payment received</th><th>Balance</th><th>Due date</th><th>Status</th><th>Actions</th></tr></thead><tbody>${rows || '<tr><td colspan="9" class="empty">No invoices recorded.</td></tr>'}</tbody></table></div></div><div class="panel"><div class="section-head"><h5>Expense register</h5>${button('Add expense', "openForm('expense')", 'plus')}</div><div class="table-responsive"><table class="table"><thead><tr><th>Description</th><th>Category</th><th>Amount</th><th>Date</th><th>Matter</th></tr></thead><tbody>${db.expenses.map(e => `<tr><td>${esc(e.description)}</td><td>${esc(e.category)}</td><td>${money(e.amount)}</td><td>${esc(e.date)}</td><td>${esc(matterName(e.matterId))}</td></tr>`).join('')}</tbody></table></div></div>` }
        function reportsPage() { return `${heading('Reports & analytics', 'MANAGEMENT INTELLIGENCE')}<div class="panel mb-4"><div class="d-flex flex-wrap justify-content-between align-items-center gap-3"><div><h5 class="mb-1">One-click reporting</h5><div class="muted">Select a period and export a consolidated management report.</div></div><div class="d-flex flex-wrap gap-2"><select id="reportPeriod" class="form-select form-select-sm" style="width:140px"><option value="daily">Daily</option><option value="weekly">Weekly</option><option value="monthly" selected>Monthly</option><option value="yearly">Yearly</option><option value="all">All time</option></select><input id="reportDate" type="date" class="form-control form-control-sm" style="width:145px" value="${today()}"><button class="btn btn-gold btn-sm" onclick="generateReport()"><i class="bi bi-file-earmark-spreadsheet me-1"></i>Generate & download</button></div></div></div><div class="row g-3 mb-4">${stat('Total matters', db.matters.length, '<i class="bi bi-briefcase"></i>', 'All registered matters')}${stat('Clients', db.clients.length, '<i class="bi bi-people"></i>', 'Relationship register')}${stat('Collected fees', money(db.payments.reduce((s, p) => s + Number(p.paid), 0)), '<i class="bi bi-cash-stack"></i>', 'Recorded receipts')}${stat('Outstanding', money(db.payments.reduce((s, p) => s + paymentDue(p), 0)), '<i class="bi bi-hourglass"></i>', 'Unpaid balances')}</div><div class="row g-3"><div class="col-lg-7">${panel('Collection & billing trend', '<div class="chart-wrap"><canvas id="mainChart"></canvas></div>')}</div><div class="col-lg-5">${panel('Practice area distribution', `<div class="py-2">${['Banking & Finance', 'Real Estate', 'Project Finance', 'Legal Audits', 'Corporate / Other'].map(a => { let n = db.matters.filter(m => m.area === a).length; return `<div class="mb-3"><div class="d-flex justify-content-between mb-1"><span>${a}</span><b>${n}</b></div><div class="progress" style="height:6px;background:#25354a"><div class="progress-bar" style="width:${db.matters.length ? n / db.matters.length * 100 : 0}%;background:var(--gold)"></div></div></div>` }).join('')}</div>`)}</div></div>` }
        function documentsPage() { return `${heading('Document register', 'KNOWLEDGE & RECORDS')}<div class="panel"><div class="section-head"><h5>Document index</h5>${button('Register document', "openForm('doc')", 'file-earmark-plus')}</div><div class="table-responsive"><table class="table"><thead><tr><th>Document title</th><th>Category</th><th>Linked client</th><th>Matter reference</th><th>Added</th><th>Notes</th></tr></thead><tbody>${db.docs.map(d => `<tr><td><b>${esc(d.title)}</b></td><td>${esc(d.category)}</td><td>${esc(clientName(d.clientId))}</td><td>${esc(matterName(d.matterId))}</td><td>${esc(d.date)}</td><td>${esc(d.notes)}</td></tr>`).join('') || '<tr><td colspan="6" class="empty">No documents registered. Use this index to track document metadata.</td></tr>'}</tbody></table></div><p class="muted small mb-0">This prototype stores document metadata only. Secure file storage and access controls must be configured in the production system.</p></div>` }
        function teamPage() { return `${heading('Team & access', 'IDENTITY & PERMISSIONS')}<div class="row g-3">${Object.entries(USERS).map(([id, u]) => `<div class="col-md-6 col-xl-3"><div class="panel"><div class="stat-icon mb-3"><i class="bi bi-person-badge"></i></div><b>${u.name}</b><div class="muted small mb-3">${u.role}</div><span class="pill ${u.owner ? 'gold' : 'blue'}">${u.owner ? 'Partner / Owner' : 'Restricted employee'}</span><p class="muted small mt-3 mb-0">${u.owner ? 'Firm-wide dashboard, finance, reports and administration.' : 'Assigned work areas only; owner finance and settings are hidden.'}</p></div></div>`).join('')}</div><div class="panel mt-3"><h5>Access control principles</h5><ul class="muted mb-0"><li>Partner accounts have owner-level access in this demo.</li><li>Employee workspace hides finance, reports, team and activity administration.</li><li>Production permissions must be enforced by the server/API, not only by interface visibility.</li></ul></div>` }
        function activityPage() { return `${heading('Activity log', 'ACCOUNTABILITY & AUDIT')}<div class="panel"><div class="section-head"><h5>Recent activity</h5><button class="btn btn-outline-gold btn-sm" onclick="exportCSV('activity')">Export log</button></div><div class="table-responsive"><table class="table"><thead><tr><th>Timestamp</th><th>User</th><th>Action</th><th>Details</th></tr></thead><tbody>${db.activity.map(a => `<tr><td>${new Date(a.date).toLocaleString('en-IN')}</td><td>${esc(a.user)}</td><td>${esc(a.action)}</td><td>${esc(a.detail)}</td></tr>`).join('') || '<tr><td colspan="4" class="empty">No activity recorded.</td></tr>'}</tbody></table></div></div>` }

        function workNow() { return new Date().toISOString() }
        function workTime(v) { return v ? new Date(v).toLocaleString('en-IN', { day: '2-digit', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit', second: '2-digit' }) : '—' }
        function workDuration(seconds) { seconds = Math.max(0, Math.floor(seconds || 0)); let h = Math.floor(seconds / 3600), m = Math.floor((seconds % 3600) / 60), s = seconds % 60; return `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}` }
        function workSeconds(w) { let total = 0; (w.segments || []).forEach(seg => { let end = seg.end ? new Date(seg.end).getTime() : Date.now(); total += Math.max(0, Math.floor((end - new Date(seg.start).getTime()) / 1000)) }); return total }
        function workEvent(w, event, detail = '') { w.history = w.history || []; w.history.unshift({ event, detail, at: workNow(), by: currentUser?.name || 'System' }); w.updatedAt = workNow() }
        function pauseActiveWork(userId, reason) { let active = db.workSessions.find(w => w.userId === userId && w.status === 'Active'); if (!active) return null; let seg = (active.segments || []).find(s => !s.end); if (seg) seg.end = workNow(); active.status = 'Paused'; active.pauseReason = reason || 'Paused'; workEvent(active, 'Paused', active.pauseReason); return active }
        function startWork() {
            const matterOptions = db.matters.map(m => ({ value: m.id, label: m.number + ' · ' + m.title }));
            const body = `<div class="row g-3">
 ${selectField('Select matter / case', 'matterId', matterOptions, '')}
 ${field('What work are you starting?', 'workTitle', 'text', '', 'required')}
 ${selectField('Work category', 'category', ['Research & case preparation', 'Drafting / documentation', 'Client communication', 'Court / hearing preparation', 'Review / approvals', 'Meeting / conference', 'Filing / compliance', 'Other'].map(x => ({ value: x, label: x })), 'Research & case preparation')}
 ${selectField('Priority', 'priority', ['Normal', 'High', 'Urgent'].map(x => ({ value: x, label: x })), 'Normal')}
 <div class="col-12"><label class="form-label">Work notes / objective</label><textarea class="form-control" name="notes" rows="2" placeholder="Briefly describe the task or expected outcome"></textarea></div>
 <div class="col-12"><label class="form-label">Reason for switching from your current work (if any)</label><input class="form-control" name="switchReason" placeholder="e.g. Urgent filing deadline / partner instruction"></div>
 </div><p class="muted small mt-3 mb-0"><i class="bi bi-clock me-1"></i>Start date and time will be captured automatically when you press Start work.</p>`;
            openModal('Start a work session', body, () => {
                let f = formData(); if (!f.matterId || !f.workTitle.trim()) return toast('Select a matter and enter the work description.');
                let previous = pauseActiveWork(currentUserKey, f.switchReason.trim() || 'Automatically paused because a new work item was started');
                let now = workNow(), matter = db.matters.find(m => m.id === f.matterId);
                let w = { id: uid(), userId: currentUserKey, userName: currentUser.name, matterId: f.matterId, matterNumber: matter?.number || '', matterTitle: matter?.title || '', workTitle: f.workTitle.trim(), category: f.category, priority: f.priority, notes: f.notes || '', status: 'Active', createdAt: now, updatedAt: now, completedAt: null, pauseReason: '', segments: [{ start: now, end: null }], history: [] };
                workEvent(w, 'Started', 'Work session started'); db.workSessions.unshift(w);
                if (previous) log('Work automatically paused', previous.workTitle + ' · ' + previous.pauseReason);
                log('Started work session', w.matterNumber + ' · ' + w.workTitle); persist(); bootstrap.Modal.getInstance($('#recordModal'))?.hide(); render(); toast('Work timer started. Date and time recorded automatically.');
            });
        }
        function pauseWork(id) {
            let w = db.workSessions.find(x => x.id === id); if (!w || w.status !== 'Active') return;
            const body = `<div class="mb-3"><div class="fw-semibold mb-2">Why are you stopping this work?</div>
 <div class="d-grid gap-2">
 <label class="form-check p-3 border rounded"><input class="form-check-input me-2" type="radio" name="stopOutcome" value="Pending" checked><b>Work is pending</b><div class="muted small ms-4">Work is not finished; continue it later.</div></label>
 <label class="form-check p-3 border rounded"><input class="form-check-input me-2" type="radio" name="stopOutcome" value="Switching to another important matter"><b>Switching to another important matter</b><div class="muted small ms-4">Pause this matter because another urgent / important task needs attention.</div></label>
 <label class="form-check p-3 border rounded"><input class="form-check-input me-2" type="radio" name="stopOutcome" value="Completed"><b>Work completed</b><div class="muted small ms-4">This work item is finished.</div></label>
 </div>
 <label class="form-label mt-3">Remarks / handover note</label><textarea class="form-control" name="stopNote" rows="3" placeholder="Add reason, pending points, next action or the matter you are switching to..."></textarea>
 <div class="muted small mt-2"><i class="bi bi-clock me-1"></i>Stop date and time will be recorded automatically.</div></div>`;
            openModal('Stop work · Update work status', body, () => {
                const f = formData(), outcome = f.stopOutcome || 'Pending', note = (f.stopNote || '').trim();
                const seg = (w.segments || []).find(s => !s.end); if (seg) seg.end = workNow();
                if (outcome === 'Completed') { w.status = 'Completed'; w.completedAt = workNow(); w.stopOutcome = 'Completed'; w.pauseReason = ''; }
                else { w.status = 'Paused'; w.completedAt = null; w.stopOutcome = outcome; w.pauseReason = note || outcome; }
                workEvent(w, outcome === 'Completed' ? 'Completed' : 'Stopped', `${outcome}${note ? ' · ' + note : ''}`);
                log('Stopped work session', w.matterNumber + ' · ' + w.workTitle + ' · ' + outcome + (note ? ' · ' + note : ''));
                persist(); bootstrap.Modal.getInstance($('#recordModal'))?.hide(); render();
                toast(outcome === 'Completed' ? 'Work marked completed. Final time saved.' : outcome === 'Pending' ? 'Work saved as pending. Timer stopped.' : 'Work paused for switching. Start the other matter when ready.');
            });
        }
        function resumeWork(id) {
            let w = db.workSessions.find(x => x.id === id); if (!w || w.status !== 'Paused') return;
            let previous = pauseActiveWork(currentUserKey, 'Automatically paused because another work item was resumed');
            let now = workNow(); w.status = 'Active'; w.pauseReason = ''; w.segments = w.segments || []; w.segments.push({ start: now, end: null }); workEvent(w, 'Resumed', 'Work resumed'); if (previous) log('Work automatically paused', previous.workTitle + ' · switched to ' + w.workTitle); log('Resumed work session', w.matterNumber + ' · ' + w.workTitle); persist(); render(); toast('Previous work resumed. Timer is running.');
        }
        function completeWork(id) {
            let w = db.workSessions.find(x => x.id === id); if (!w || w.status === 'Completed') return;
            if (!confirm('Mark this work item as completed? This will stop the timer and save the final duration.')) return;
            let seg = (w.segments || []).find(s => !s.end); if (seg) seg.end = workNow(); w.status = 'Completed'; w.completedAt = workNow(); workEvent(w, 'Completed', 'Work marked as completed'); log('Completed work session', w.matterNumber + ' · ' + w.workTitle + ' · ' + workDuration(workSeconds(w))); persist(); render(); toast('Work completed and total time saved.');
        }
        function viewWorkHistory(id) {
            let w = db.workSessions.find(x => x.id === id); if (!w) return;
            let segments = (w.segments || []).map((s, i) => `<tr><td>${i + 1}</td><td>${workTime(s.start)}</td><td>${workTime(s.end)}</td><td>${workDuration(Math.max(0, Math.floor(((s.end ? new Date(s.end).getTime() : Date.now()) - new Date(s.start).getTime()) / 1000)))}</td></tr>`).join('');
            let events = (w.history || []).map(h => `<div class="alert-row"><span class="alert-dot ${h.event === 'Completed' ? '' : 'gold'}"></span><div class="flex-grow-1"><b>${esc(h.event)}</b><div class="muted">${esc(h.detail || '')}</div><small class="muted">${esc(h.by)} · ${workTime(h.at)}</small></div></div>`).join('');
            openModal('Work history · ' + w.matterNumber, `<div class="mb-3"><h5>${esc(w.workTitle)}</h5><div class="muted">${esc(w.matterTitle)} · ${esc(w.userName)}</div><div class="mt-2"><span class="pill ${w.status === 'Active' ? 'green' : w.status === 'Paused' ? 'gold' : 'blue'}">${esc(w.status)}</span> <span class="pill">${esc(w.priority)}</span></div><div class="mt-2"><b>Total tracked time: ${workDuration(workSeconds(w))}</b></div><div class="muted small">Started: ${workTime(w.createdAt)} · ${w.completedAt ? 'Completed: ' + workTime(w.completedAt) : 'Last updated: ' + workTime(w.updatedAt)}</div></div><h6 class="mt-3">Time segments</h6><div class="table-responsive"><table class="table"><thead><tr><th>#</th><th>Started</th><th>Stopped</th><th>Duration</th></tr></thead><tbody>${segments}</tbody></table></div><h6 class="mt-3">Activity timeline</h6>${events || '<div class="muted">No history available.</div>'}<div class="muted small mt-3">Original notes: ${esc(w.notes || '—')}</div><div class="muted small mt-1">Stop outcome: ${esc(w.stopOutcome || '—')} ${w.pauseReason ? '· ' + esc(w.pauseReason) : ''}</div>`, null);
        }
        function exportWorkHistory() {
            let rows = [['Employee', 'Matter reference', 'Matter title', 'Work item', 'Category', 'Priority', 'Status', 'Segment start', 'Segment end', 'Segment duration (seconds)', 'Total duration (seconds)', 'Notes']];
            db.workSessions.forEach(w => (w.segments || []).forEach(s => rows.push([w.userName, w.matterNumber, w.matterTitle, w.workTitle, w.category, w.priority, w.status, s.start, s.end || 'Running', Math.max(0, Math.floor(((s.end ? new Date(s.end).getTime() : Date.now()) - new Date(s.start).getTime()) / 1000)), workSeconds(w), w.notes || ''])));
            let csv = rows.map(r => r.map(v => '"' + String(v ?? '').replace(/"/g, '""') + '"').join(',')).join('\n'); download(csv, `anvaya-work-history-${today()}.csv`, 'text/csv'); log('Exported work history', 'Live work tracker CSV'); toast('Work history exported.');
        }
        function workTrackerPage() {
            let visible = db.workSessions.filter(w => currentUser.owner || w.userId === currentUserKey);
            let live = visible.filter(w => w.status === 'Active').sort((a, b) => new Date(b.updatedAt) - new Date(a.updatedAt));
            let mine = visible.filter(w => w.userId === currentUserKey).sort((a, b) => new Date(b.updatedAt) - new Date(a.updatedAt));
            let history = visible.slice().sort((a, b) => new Date(b.updatedAt) - new Date(a.updatedAt));
            let liveRows = live.map(w => `<tr><td><b>${esc(w.userName)}</b><div class="muted">${esc(w.category)}</div></td><td><b>${esc(w.matterNumber)}</b><div class="muted">${esc(w.matterTitle)}</div></td><td>${esc(w.workTitle)}<div class="muted">${esc(w.priority)} priority</div></td><td>${workTime(w.createdAt)}</td><td><span class="live-duration" data-id="${w.id}">${workDuration(workSeconds(w))}</span></td><td><span class="pill green">Live</span></td><td><button class="action-btn" onclick="viewWorkHistory('${w.id}')"><i class="bi bi-clock-history"></i></button></td></tr>`).join('');
            let mineRows = mine.map(w => `<tr><td><b>${esc(w.matterNumber)}</b><div class="muted">${esc(w.matterTitle)}</div></td><td>${esc(w.workTitle)}</td><td><span class="pill ${w.status === 'Active' ? 'green' : w.status === 'Paused' ? 'gold' : 'blue'}">${esc(w.status)}</span></td><td><b>${workDuration(workSeconds(w))}</b></td><td>${workTime(w.updatedAt)}</td><td><div class="d-flex gap-1 flex-wrap">${w.status === 'Active' ? `<button class="action-btn" onclick="pauseWork('${w.id}')"><i class="bi bi-stop-circle me-1"></i>Stop work</button>` : ''}${w.status === 'Paused' ? `<button class="action-btn" onclick="resumeWork('${w.id}')"><i class="bi bi-play-fill me-1"></i>Resume</button>` : ''}<button class="action-btn" onclick="viewWorkHistory('${w.id}')"><i class="bi bi-clock-history"></i></button></div></td></tr>`).join('');
            let historyRows = history.map(w => `<tr><td>${workTime(w.createdAt)}</td><td>${esc(w.userName)}</td><td><b>${esc(w.matterNumber)}</b><div class="muted">${esc(w.matterTitle)}</div></td><td>${esc(w.workTitle)}</td><td><span class="pill ${w.status === 'Active' ? 'green' : w.status === 'Paused' ? 'gold' : 'blue'}">${esc(w.status)}</span></td><td><b>${workDuration(workSeconds(w))}</b></td><td><button class="action-btn" onclick="viewWorkHistory('${w.id}')"><i class="bi bi-clock-history me-1"></i>History</button></td></tr>`).join('');
            return `${heading('Live Work Tracker', 'TIME, OWNERSHIP & ACCOUNTABILITY')}
 <div class="d-flex flex-wrap justify-content-between align-items-center gap-2 mb-4"><div class="muted">Start, pause, switch and resume matter work. Every time segment is timestamped automatically.</div><button class="btn btn-gold btn-sm" onclick="startWork()"><i class="bi bi-play-circle me-1"></i>Start new work</button></div>
 <div class="row g-3 mb-4">${stat('Currently live', live.length, '<i class="bi bi-broadcast"></i>', 'Active work sessions')}${stat('My work items', mine.length, '<i class="bi bi-person-workspace"></i>', 'Including paused & completed')}${stat('My tracked time', workDuration(mine.reduce((s, w) => s + workSeconds(w), 0)), '<i class="bi bi-stopwatch"></i>', 'Total across all my work')}${stat('Team members tracked', new Set(live.map(w => w.userId)).size, '<i class="bi bi-people"></i>', 'With a live timer right now')}</div>
 <div class="panel mb-4"><div class="section-head"><h5><i class="bi bi-broadcast text-success me-2"></i>Who is working right now</h5><span class="pill green">${live.length} active</span></div><div class="table-responsive"><table class="table"><thead><tr><th>Team member</th><th>Matter / case</th><th>Current activity</th><th>Started at</th><th>Elapsed</th><th>Status</th><th>Details</th></tr></thead><tbody>${liveRows || '<tr><td colspan="7" class="empty">No active work sessions at the moment.</td></tr>'}</tbody></table></div>${currentUser.owner ? '<div class="muted small mt-2">Partner view: firm-wide live activity across all users recorded in this workspace.</div>' : '<div class="muted small mt-2">Your live work is visible here. Partners can view firm-wide activity from their accounts.</div>'}</div>
 <div class="panel mb-4"><div class="section-head"><h5>My work sessions</h5><span class="muted small">Pause · resume · complete</span></div><div class="table-responsive"><table class="table"><thead><tr><th>Matter / case</th><th>Work item</th><th>Status</th><th>Tracked time</th><th>Last update</th><th>Actions</th></tr></thead><tbody>${mineRows || '<tr><td colspan="6" class="empty">You have not started any work yet. Select Start new work to begin.</td></tr>'}</tbody></table></div></div>
 <div class="panel"><div class="section-head"><h5>Work history</h5>${currentUser.owner ? '<button class="btn btn-outline-gold btn-sm" onclick="exportWorkHistory()"><i class="bi bi-download me-1"></i>Export work log</button>' : ''}</div><div class="table-responsive"><table class="table"><thead><tr><th>Started</th><th>Team member</th><th>Matter / case</th><th>Work item</th><th>Status</th><th>Total time</th><th>Timeline</th></tr></thead><tbody>${historyRows || '<tr><td colspan="7" class="empty">No work history recorded yet.</td></tr>'}</tbody></table></div></div>`;
        }
        function startWorkTicker() { if (workTicker) clearInterval(workTicker); workTicker = setInterval(() => { document.querySelectorAll('.live-duration[data-id]').forEach(el => { let w = db.workSessions.find(x => x.id === el.dataset.id); if (w) el.textContent = workDuration(workSeconds(w)) }) }, 1000) }

        function drawChart() { let c = $('#mainChart'); if (!c || !window.Chart) return; if (chart) chart.destroy(); let labels = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']; let billed = Array(12).fill(0), received = Array(12).fill(0); db.payments.forEach(p => { let d = new Date(p.date || today()); if (!isNaN(d)) { billed[d.getMonth()] += Number(p.amount); received[d.getMonth()] += Number(p.paid) } }); chart = new Chart(c, { type: 'bar', data: { labels, datasets: [{ label: 'Invoiced', data: billed, backgroundColor: '#c7a66a99', borderRadius: 5 }, { label: 'Payment received', data: received, backgroundColor: '#55c59a99', borderRadius: 5 }] }, options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { labels: { color: '#aab7c8', usePointStyle: true } } }, scales: { x: { ticks: { color: '#8797ac' }, grid: { display: false } }, y: { ticks: { color: '#8797ac', callback: v => '₹' + v.toLocaleString('en-IN') }, grid: { color: '#26354b' } } } } }) }
        function openModal(title, body, save) { $('#modalTitle').textContent = title; $('#modalBody').innerHTML = body; $('#modalSave').style.display = save ? '' : 'none'; $('#modalSave').onclick = save || null; new bootstrap.Modal($('#recordModal')).show() }
        function field(label, name, type = 'text', value = '', extra = '') { return `<div class="col-md-6"><label class="form-label">${label}</label><input class="form-control" name="${name}" type="${type}" value="${esc(value)}" ${extra}></div>` }
        function selectField(label, name, opts, value = '') { return `<div class="col-md-6"><label class="form-label">${label}</label><select class="form-select" name="${name}">${opts.map(o => `<option value="${esc(o.value)}" ${o.value === value ? 'selected' : ''}>${esc(o.label)}</option>`).join('')}</select></div>` }
        function options(arr, selected) { return arr.map(x => ({ value: x.value, label: x.label })) }
        function openForm(type, record = null) {
            let r = record || {}, body = '', title = '', save = () => { }; const clientOpts = db.clients.map(c => ({ value: c.id, label: c.name })), matterOpts = db.matters.map(m => ({ value: m.id, label: m.number + ' · ' + m.title })), partnerOpts = Object.entries(USERS).filter(([k, v]) => v.owner).map(([k, v]) => ({ value: k, label: v.name })), effortOpts = Object.entries(USERS).map(([k, v]) => ({ value: k, label: v.name }));
            if (type === 'client') { title = record ? 'Edit client' : 'Add new client'; body = `<div class="row g-3">${field('Client / organisation name', 'name', 'text', r.name || '', 'required')}${field('Contact person', 'contact', 'text', r.contact || '')}${field('Email address', 'email', 'email', r.email || '')}${field('Phone number', 'phone', 'tel', r.phone || '')}${selectField('Client type', 'type', ['Corporate', 'Institutional', 'Individual', 'Government'].map(x => ({ value: x, label: x })), r.type || 'Corporate')}${field('City / office', 'city', 'text', r.city || 'Mumbai')}${selectField('Relationship partner', 'partner', partnerOpts, r.partner || 'ashok')}<div class="col-12"><label class="form-label">Relationship notes</label><textarea class="form-control" name="notes" rows="2">${esc(r.notes || '')}</textarea></div></div>`; save = () => { let f = formData(); if (!f.name) return toast('Client name is required'); if (record) Object.assign(r, f); else db.clients.unshift({ id: uid(), ...f, created: today() }); log(record ? 'Updated client' : 'Added client', f.name); finish('Client saved successfully.') } }
            if (type === 'matter') { title = record ? 'Edit matter' : 'Create new matter'; body = `<div class="row g-3">${field('Matter reference', 'number', 'text', r.number || 'AL/2026/001', 'required')}${field('Matter title', 'title', 'text', r.title || '', 'required')}${selectField('Client', 'clientId', clientOpts, r.clientId || db.clients[0]?.id || '')}${selectField('Practice area', 'area', ['Banking & Finance', 'Real Estate', 'Project Finance', 'Legal Audits', 'Corporate / Other'].map(x => ({ value: x, label: x })), r.area || 'Real Estate')}${field('Name of corporate / company', 'companyName', 'text', r.companyName || '')}${selectField('Responsible partner', 'partner', partnerOpts, r.partner || 'ashok')}${selectField('Matters efforts by', 'effortsBy', effortOpts, r.effortsBy || currentUserKey || 'employee')}${selectField('Status', 'status', ['Open', 'In Progress', 'Under Review', 'On Hold', 'Closed'].map(x => ({ value: x, label: x })), r.status || 'Open')}${field('Next deadline', 'due', 'date', r.due || today())}<div class="col-12"><label class="form-label">Matter description / notes</label><textarea class="form-control" name="description" rows="2">${esc(r.description || '')}</textarea></div></div>`; save = () => { let f = formData(); if (!f.number || !f.title) return toast('Matter reference and title are required'); if (record) Object.assign(r, f); else db.matters.unshift({ id: uid(), ...f }); log(record ? 'Updated matter' : 'Created matter', f.number + ' · ' + f.title); finish('Matter saved successfully.') } }
            if (type === 'payment') { title = record ? 'Edit invoice' : 'Record invoice / payment'; body = `<div class="row g-3">${field('Invoice number', 'invoice', 'text', r.invoice || 'INV-' + new Date().getFullYear() + '-' + String(db.payments.length + 1).padStart(3, '0'), 'required')}${selectField('Client', 'clientId', clientOpts, r.clientId || db.clients[0]?.id || '')}${selectField('Matter number / name', 'matterId', [{ value: '', label: 'Select matter (optional)' }, ...matterOpts], r.matterId || '')}${field('Invoice amount (₹)', 'amount', 'number', r.amount || '', 'min="0" required')}${field('Payment received (₹)', 'paid', 'number', r.paid || 0, 'min="0"')}${field('Invoice date', 'date', 'date', r.date || today())}${field('Payment due date', 'due', 'date', r.due || new Date(Date.now() + 10 * 86400000).toISOString().slice(0, 10))}${field('Description', 'description', 'text', r.description || 'Professional fees')}</div><p class="muted small mt-3 mb-0">Default due date is 10 days from today. Outstanding balances trigger follow-up alerts after 10 days or when overdue.</p>`; save = () => { let f = formData(); f.amount = +f.amount; f.paid = +f.paid; if (!f.invoice || f.amount <= 0 || f.paid > f.amount) return toast('Check invoice number, invoice amount and payment received.'); const linkedMatter = db.matters.find(m => m.id === f.matterId); f.matterNumber = linkedMatter?.number || ''; f.matterTitle = linkedMatter?.title || ''; f.status = f.paid >= f.amount ? 'Paid' : f.paid > 0 ? 'Part-paid' : 'Pending'; if (record) Object.assign(r, f); else db.payments.unshift({ id: uid(), ...f }); log(record ? 'Updated invoice' : 'Recorded invoice', f.invoice + ' · ' + money(f.amount)); finish('Invoice saved successfully.') } }
            if (type === 'task') { title = record ? 'Edit task' : 'Assign a task'; body = `<div class="row g-3">${field('Task title', 'title', 'text', r.title || '', 'required')}${selectField('Linked matter', 'matterId', [{ value: '', label: 'General task' }, ...matterOpts], r.matterId || '')}${field('Assigned to', 'assignee', 'text', r.assignee || 'Employee Workspace')}${selectField('Priority', 'priority', ['Low', 'Medium', 'High', 'Urgent'].map(x => ({ value: x, label: x })), r.priority || 'Medium')}${field('Due date', 'due', 'date', r.due || today())}${selectField('Status', 'status', ['Pending', 'In Progress', 'Under Review', 'Completed'].map(x => ({ value: x, label: x })), r.status || 'Pending')}</div>`; save = () => { let f = formData(); if (!f.title) return toast('Task title is required'); if (record) Object.assign(r, f); else db.tasks.unshift({ id: uid(), ...f }); log(record ? 'Updated task' : 'Assigned task', f.title); finish('Task saved successfully.') } }
            if (type === 'expense') { title = 'Record expense'; body = `<div class="row g-3">${field('Expense description', 'description', 'text', '', 'required')}${field('Category', 'category', 'text', 'Matter expense')}${field('Amount (₹)', 'amount', 'number', '', 'min="1" required')}${field('Date', 'date', 'date', today())}${selectField('Linked matter', 'matterId', [{ value: '', label: 'General expense' }, ...matterOpts], '')}</div>`; save = () => { let f = formData(); f.amount = +f.amount; if (!f.description || f.amount <= 0) return toast('Enter expense description and amount'); db.expenses.unshift({ id: uid(), ...f }); log('Recorded expense', f.description + ' · ' + money(f.amount)); finish('Expense recorded.') } }
            if (type === 'doc') { title = 'Register document'; body = `<div class="row g-3">${field('Document title', 'title', 'text', '', 'required')}${field('Category', 'category', 'text', 'Agreement / Pleading')}${selectField('Linked client', 'clientId', [{ value: '', label: 'Not linked' }, ...clientOpts], '')}${selectField('Linked matter', 'matterId', [{ value: '', label: 'Not linked' }, ...matterOpts], '')}${field('Date added', 'date', 'date', today())}<div class="col-12"><label class="form-label">Notes / secure storage reference</label><textarea class="form-control" name="notes" rows="2"></textarea></div></div>`; save = () => { let f = formData(); if (!f.title) return toast('Document title is required'); db.docs.unshift({ id: uid(), ...f }); log('Registered document', f.title); finish('Document registered.') } }
            modalAction = save; openModal(title, body, save)
        }
        function formData() { return Object.fromEntries([...$('#modalBody').querySelectorAll('[name]')].map(x => [x.name, x.value])) }
        function finish(msg) { persist(); bootstrap.Modal.getInstance($('#recordModal'))?.hide(); render(); toast(msg) }
        function editRecord(type, id) { let key = { client: 'clients', matter: 'matters', payment: 'payments', task: 'tasks' }[type], r = db[key].find(x => x.id === id); openForm(type, r) }
        function viewClient(id) { let c = db.clients.find(x => x.id === id), ms = db.matters.filter(m => m.clientId === id), ps = db.payments.filter(p => p.clientId === id); openModal(c.name, `<div class="row g-3 mb-3"><div class="col-md-6"><small class="muted">CONTACT</small><div>${esc(c.contact)}</div><div>${esc(c.email)}</div><div>${esc(c.phone)}</div></div><div class="col-md-6"><small class="muted">RELATIONSHIP</small><div>${esc(c.type)} · ${esc(c.city)}</div><div>${USERS[c.partner]?.name || '—'}</div></div></div><h6>Matters (${ms.length})</h6>${ms.map(m => `<div class="alert-row"><div><b>${esc(m.number)}</b><div class="muted">${esc(m.title)} · ${esc(m.status)}</div></div></div>`).join('') || '<p class="muted">No linked matters.</p>'}<h6 class="mt-3">Payment position</h6>${ps.map(p => `<div class="d-flex justify-content-between py-2 border-bottom" style="border-color:var(--line)!important"><span>${esc(p.invoice)}</span><b>${money(paymentDue(p))} due</b></div>`).join('') || '<p class="muted">No invoices.</p>'}<p class="muted mt-3 mb-0">${esc(c.notes || '')}</p>`, null) }
        function viewMatter(id) { let m = db.matters.find(x => x.id === id), ts = db.tasks.filter(t => t.matterId === id); openModal(m.number, `<h5>${esc(m.title)}</h5><p class="muted">${esc(clientName(m.clientId))} · ${esc(m.area)}</p><div class="row g-3"><div class="col-6"><small class="muted">CORPORATE / COMPANY</small><div>${esc(m.companyName || '—')}</div></div><div class="col-6"><small class="muted">MATTERS EFFORTS BY</small><div>${USERS[m.effortsBy]?.name || esc(m.effortsBy || '—')}</div></div><div class="col-6"><small class="muted">RESPONSIBLE PARTNER</small><div>${USERS[m.partner]?.name || '—'}</div></div><div class="col-6"><small class="muted">NEXT DEADLINE</small><div>${esc(m.due || '—')}</div></div><div class="col-6"><small class="muted">STATUS</small><div>${statusPill(m.status)}</div></div></div><hr style="border-color:var(--line)"><b>Tasks linked to matter</b>${ts.map(t => `<div class="alert-row"><div>${esc(t.title)}<div class="muted">${esc(t.assignee)} · ${esc(t.status)}</div></div></div>`).join('') || '<p class="muted mt-2">No linked tasks.</p>'}<p class="muted mt-3">${esc(m.description || '')}</p>`, null) }
        function toggleTask(id) { let t = db.tasks.find(x => x.id === id); t.status = t.status === 'Completed' ? 'Pending' : 'Completed'; log('Updated task status', t.title + ' → ' + t.status); persist(); render(); toast('Task status updated.') }
        function receivePayment(id) { let p = db.payments.find(x => x.id === id), amount = prompt('Enter amount received (₹):', paymentDue(p)); if (amount === null) return; let n = Number(amount); if (!Number.isFinite(n) || n <= 0 || n > paymentDue(p)) return toast('Enter a valid amount up to ' + money(paymentDue(p))); p.paid = Number(p.paid) + n; p.status = p.paid >= p.amount ? 'Paid' : 'Part-paid'; log('Payment received', p.invoice + ' · ' + money(n)); persist(); render(); toast('Payment recorded.') }
        function exportCSV(kind) { let data = db[kind] || []; if (!data.length) return toast('No records to export.'); let keys = [...new Set(data.flatMap(o => Object.keys(o)))], csv = [keys.join(','), ...data.map(o => keys.map(k => '"' + String(o[k] ?? '').replace(/"/g, '""') + '"').join(','))].join('\n'); download(csv, `anvaya-${kind}-${today()}.csv`, 'text/csv'); log('Exported report', kind + ' CSV'); }
        function download(content, name, type) { let b = new Blob([content], { type }), u = URL.createObjectURL(b), a = document.createElement('a'); a.href = u; a.download = name; a.click(); URL.revokeObjectURL(u) }
        function generateReport() { let period = $('#reportPeriod').value, ref = new Date($('#reportDate').value || today()), start = new Date(ref), end = new Date(ref); if (period === 'daily') { } else if (period === 'weekly') { start.setDate(ref.getDate() - ref.getDay()); end.setDate(start.getDate() + 6) } else if (period === 'monthly') { start.setDate(1); end.setMonth(ref.getMonth() + 1, 0) } else if (period === 'yearly') { start.setMonth(0, 1); end.setMonth(11, 31) } else { start = new Date('2000-01-01'); end = new Date('2100-01-01') } let inRange = d => { let x = new Date(d || today()); return x >= start && x <= end }, payments = db.payments.filter(p => inRange(p.date)), tasks = db.tasks.filter(t => inRange(t.due)), matters = db.matters.filter(m => inRange(m.due)), expenses = db.expenses.filter(e => inRange(e.date)); let rows = [['ANVAYA LEGAL – MANAGEMENT REPORT'], ['Period', period], ['From', start.toISOString().slice(0, 10)], ['To', end.toISOString().slice(0, 10)], [], ['FINANCIAL SUMMARY'], ['Invoiced', payments.reduce((s, p) => s + Number(p.amount), 0)], ['Payment received', payments.reduce((s, p) => s + Number(p.paid), 0)], ['Outstanding', payments.reduce((s, p) => s + paymentDue(p), 0)], ['Expenses', expenses.reduce((s, e) => s + Number(e.amount), 0)], [], ['INVOICES'], ['Invoice', 'Client', 'Matter number', 'Matter name', 'Invoice amount', 'Payment received', 'Outstanding', 'Due date'], ...payments.map(p => [p.invoice, clientName(p.clientId), db.matters.find(m => m.id === p.matterId)?.number || p.matterNumber || '', db.matters.find(m => m.id === p.matterId)?.title || p.matterTitle || '', p.amount, p.paid, paymentDue(p), p.due]), [], ['MATTERS'], ['Matter', 'Client', 'Practice area', 'Status', 'Deadline'], ...matters.map(m => [m.number, clientName(m.clientId), m.area, m.status, m.due]), [], ['TASKS'], ['Task', 'Assignee', 'Priority', 'Status', 'Due'], ...tasks.map(t => [t.title, t.assignee, t.priority, t.status, t.due])]; let csv = rows.map(r => r.map(v => '"' + String(v ?? '').replace(/"/g, '""') + '"').join(',')).join('\n'); download(csv, `anvaya-${period}-report-${today()}.csv`, 'text/csv'); log('Generated report', period + ' report'); toast('Your ' + period + ' report is ready.') }
        $('#globalSearch').addEventListener('keydown', e => { if (e.key !== 'Enter') return; let q = e.target.value.toLowerCase().trim(); if (!q) return; let matches = [...db.clients.filter(c => (c.name + ' ' + c.contact + ' ' + c.email).toLowerCase().includes(q)).map(c => 'Client: ' + c.name), ...db.matters.filter(m => (m.number + ' ' + m.title + ' ' + clientName(m.clientId)).toLowerCase().includes(q)).map(m => 'Matter: ' + m.number + ' – ' + m.title)]; openModal('Search results', matches.map(x => `<div class="alert-row">${esc(x)}</div>`).join('') || '<div class="empty">No matches found.</div>', null) });
        persist();
    </script>
</body>
</html>
