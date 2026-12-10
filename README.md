<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#0f172a">
    <title>Raj Optical Kota - Official Online Eyewear Store</title>
    <link rel="manifest" id="dynamicManifest">
    <style>
        :root { --primary: #0f172a; --accent: #2563eb; --success: #16a34a; --whatsapp: #25D366; --danger: #dc2626; --warning: #d97706; --bg: #f1f5f9; }
        * { box-sizing: border-box; font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; margin: 0; padding: 0; }
        body { background: var(--bg); color: #1e293b; padding-bottom: 60px; }
        .top-banner { background: linear-gradient(90deg, #1e3a8a, #2563eb); color: #fff; text-align: center; padding: 10px 15px; font-size: 14px; font-weight: 600; }
        .policy-bar { background: #fef08a; color: #854d0e; text-align: center; padding: 9px 15px; font-size: 13px; font-weight: 700; border-bottom: 2px solid #fde047; }
        header { background: #fff; padding: 12px 20px; display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; box-shadow: 0 2px 10px rgba(0,0,0,0.08); position: sticky; top: 0; z-index: 100; }
        .brand { display: flex; align-items: center; gap: 12px; }
        .brand img { width: 56px; height: 56px; border-radius: 50%; object-fit: cover; border: 2px solid var(--accent); background: #eff6ff; }
        .brand h1 { font-size: 20px; color: var(--primary); }
        .brand p { font-size: 12px; color: #475569; margin-top: 2px; }
        .live-badge { display: inline-flex; align-items: center; gap: 5px; background: #dcfce7; color: #166534; font-size: 11px; font-weight: 700; padding: 2px 8px; border-radius: 12px; margin-top: 4px; }
        .live-dot { width: 7px; height: 7px; background: #16a34a; border-radius: 50%; display: inline-block; }
        .nav-btns { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 6px; }
        button { cursor: pointer; border: none; border-radius: 7px; padding: 9px 14px; font-weight: 600; font-size: 13px; transition: 0.2s; }
        .btn-primary { background: var(--accent); color: #fff; }
        .btn-dark { background: var(--primary); color: #fff; }
        .btn-success { background: var(--success); color: #fff; }
        .btn-warning { background: var(--warning); color: #fff; }
        .btn-wa { background: var(--whatsapp); color: #fff; font-size: 15px; }
        .btn-danger { background: var(--danger); color: #fff; }
        .btn-outline { background: #fff; border: 1px solid #cbd5e1; color: #334155; }
        .container { max-width: 1200px; margin: 0 auto; padding: 0 15px; }

        /* Hero Offer Card */
        .hero-offer-card {
            background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 55%, #2563eb 100%);
            color: #fff;
            border-radius: 16px;
            padding: 20px 22px;
            margin-top: 15px;
            box-shadow: 0 10px 25px rgba(37, 99, 235, 0.25);
            border: 2px solid #60a5fa;
        }
        .hero-tag {
            display: inline-block;
            background: #facc15;
            color: #0f172a;
            font-weight: 800;
            font-size: 12px;
            padding: 4px 12px;
            border-radius: 20px;
            margin-bottom: 8px;
        }
        .hero-offer-card h2 { font-size: 21px; line-height: 1.35; margin-bottom: 8px; color: #fff; }
        .hero-highlight { color: #fde047; font-weight: 900; text-decoration: underline; }
        .hero-details { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px; font-size: 13px; }
        .hero-pill { background: rgba(255, 255, 255, 0.14); border: 1px solid rgba(255, 255, 255, 0.28); padding: 6px 12px; border-radius: 8px; font-weight: 600; }

        .ad-banner { background: #0f172a; color: #fff; border-radius: 12px; padding: 15px; margin-top: 15px; display: none; text-align: center; }
        .ad-banner h3 { font-size: 15px; margin-bottom: 8px; color: #93c5fd; }
        .ad-banner video { width: 100%; max-width: 650px; max-height: 340px; border-radius: 8px; background: #000; }
        .filters { background: #fff; padding: 12px; border-radius: 10px; margin: 15px 0; display: flex; flex-wrap: wrap; gap: 10px; box-shadow: 0 1px 4px rgba(0,0,0,0.05); }
        .filters select, .filters input { padding: 9px 12px; border: 1px solid #cbd5e1; border-radius: 6px; background: #f8fafc; font-size: 13px; flex: 1; min-width: 140px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 20px; margin-top: 10px; }
        .card { background: #fff; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,0.06); display: flex; flex-direction: column; justify-content: space-between; border: 1px solid #e2e8f0; }
        .card-media { position: relative; height: 240px; background: #e2e8f0; overflow: hidden; }
        .card-media img, .card-media video { width: 100%; height: 100%; object-fit: cover; }
        .thumb-row { display: flex; gap: 6px; padding: 8px 10px; background: #f8fafc; border-bottom: 1px solid #e2e8f0; overflow-x: auto; }
        .thumb-row img, .thumb-row span { width: 46px; height: 46px; object-fit: cover; border-radius: 6px; cursor: pointer; border: 2px solid transparent; flex-shrink: 0; display: flex; align-items: center; justify-content: center; background: #0f172a; color: #fff; font-size: 11px; font-weight: bold; }
        .thumb-row img.active, .thumb-row span.active { border-color: var(--accent); }
        .card-body { padding: 14px; }
        .badge { display: inline-block; background: #dbeafe; color: #1e40af; font-size: 11px; padding: 3px 8px; border-radius: 4px; font-weight: 700; margin-bottom: 6px; }
        .price { font-size: 21px; font-weight: 800; color: var(--success); margin: 6px 0; }
        .mrp-strike { font-size: 14px; color: #94a3b8; text-decoration: line-through; font-weight: 500; margin-left: 6px; }
        .meta { font-size: 13px; color: #475569; line-height: 1.5; }
        .desc-text { font-size: 12px; color: #64748b; margin-top: 5px; background: #f8fafc; padding: 6px 8px; border-radius: 6px; }
        .policy-tag { display: inline-block; margin-top: 6px; font-size: 11px; color: #854d0e; background: #fef9c3; padding: 3px 7px; border-radius: 4px; font-weight: 600; }
        .modal { display: none; position: fixed; inset: 0; background: rgba(15, 23, 42, 0.75); z-index: 1000; overflow-y: auto; padding: 15px; }
        .modal-content { background: #fff; max-width: 780px; margin: 15px auto; border-radius: 14px; padding: 22px; position: relative; }
        .close-btn { position: absolute; right: 15px; top: 15px; background: #e2e8f0; color: #0f172a; width: 34px; height: 34px; border-radius: 50%; font-size: 16px; }
        
        /* Admin Tabs */
        .tabs { display: flex; flex-wrap: wrap; gap: 6px; border-bottom: 2px solid #e2e8f0; padding-bottom: 12px; margin: 12px 0 16px; }
        .tab-btn { background: #f1f5f9; border: 1px solid #cbd5e1; color: #1e293b; padding: 8px 12px; border-radius: 7px; font-size: 12px; font-weight: 700; }
        .tab-btn.active-tab { background: var(--accent); color: #fff; border-color: var(--accent); }
        
        .form-group { margin-bottom: 12px; }
        .form-group label { display: block; font-size: 13px; font-weight: 600; margin-bottom: 4px; }
        .form-group input, .form-group select, .form-group textarea { width: 100%; padding: 9px 11px; border: 1px solid #cbd5e1; border-radius: 6px; font-size: 14px; }
        .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
        @media (max-width: 550px) { .row-2 { grid-template-columns: 1fr; } }
        .admin-section { display: none; }
        .admin-section.active { display: block; }
        .list-item { display: flex; justify-content: space-between; align-items: center; padding: 12px; border: 1px solid #e2e8f0; border-radius: 8px; margin-bottom: 10px; background: #f8fafc; gap: 10px; flex-wrap: wrap; }
        .summary-box { background: #f0fdf4; border: 1px solid #bbf7d0; padding: 12px; border-radius: 8px; margin: 12px 0; }
        
        /* Eye Power Table */
        .power-box { background: #eff6ff; border: 1px solid #bfdbfe; padding: 12px; border-radius: 8px; margin-bottom: 12px; display: none; }
        .power-table { width: 100%; border-collapse: collapse; margin-top: 8px; background: #fff; border-radius: 6px; overflow: hidden; }
        .power-table th, .power-table td { border: 1px solid #cbd5e1; padding: 6px; text-align: center; font-size: 12px; }
        .power-table th { background: #1e3a8a; color: #fff; }
        .power-table input { width: 100%; padding: 6px 4px; border: 1px solid #e2e8f0; border-radius: 4px; text-align: center; font-size: 13px; }

        /* Coupon & UPI Box */
        .coupon-box { background: #fefce8; border: 2px dashed #eab308; padding: 11px 12px; border-radius: 8px; margin-bottom: 12px; }
        .coupon-row { display: flex; gap: 8px; margin-top: 6px; }
        .coupon-row input { flex: 1; text-transform: uppercase; font-weight: 700; }
        .upi-box { background: #fff; border: 2px dashed #2563eb; border-radius: 10px; padding: 14px; text-align: center; margin: 12px 0; }
        .upi-box img { width: 185px; height: 185px; border: 1px solid #e2e8f0; border-radius: 8px; padding: 5px; background: #fff; margin: 8px auto; display: block; }
        .upi-badge { background: #dbeafe; color: #1e40af; padding: 4px 10px; border-radius: 6px; font-weight: 700; font-size: 13px; display: inline-block; margin-top: 4px; }

        /* Status Tracker */
        .track-steps { display: flex; justify-content: space-between; margin: 10px 0; font-size: 11px; width: 100%; background: #e2e8f0; border-radius: 20px; padding: 4px; gap: 3px; }
        .track-step { flex: 1; text-align: center; padding: 5px 3px; border-radius: 15px; font-weight: 600; color: #475569; }
