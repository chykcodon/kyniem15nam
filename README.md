<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kỷ Niệm 15 Năm Ra Trường | Niên Khóa 2008 - 2011</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&family=Playfair+Display:wght@700&family=Saira+Condensed:wght@400;700&display=swap" rel="stylesheet">
    <style>
        /* 1. Reset & Base Styles */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Roboto', sans-serif;
            background-color: #f4f7f6;
            color: #2c3e50;
            line-height: 1.6;
        }

        /* 2. Hero Section - Phong cách hoài niệm */
        .hero {
            height: 60vh;
            background: linear-gradient(rgba(10, 50, 80, 0.7), rgba(10, 50, 80, 0.7)), 
                        url('https://images.unsplash.com/photo-1523050335456-c922cd827fc0?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            text-align: center;
            padding: 20px;
        }

        .hero h1 {
            font-family: 'Saira Condensed', sans-serif;
            font-size: 2.5rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 5px;
        }

        .hero span {
            font-size: 1.3rem;
            background: #d4a373;
            padding: 2px 15px;
            border-radius: 5px;
        }

        /* 3. Invitation Card */
        .container {
            max-width: 700px;
            margin: -60px auto 40px;
            background: white;
            padding: 40px 30px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.15);
            position: relative;
        }

        .intro {
            font-style: italic;
            color: #555;
            margin-bottom: 30px;
            border-left: 4px solid #d4a373;
            padding-left: 15px;
            text-align: justify;
        }

        .info-section {
            text-align: left;
            margin-bottom: 30px;
        }

        .info-section h2 {
            font-family: 'Saira Condensed', sans-serif;
            color: #0a3250;
            border-bottom: 2px solid #eee;
            margin-bottom: 15px;
            padding-bottom: 5px;
        }

        .info-list { list-style: none; }
        .info-list li {
            margin-bottom: 10px;
            display: flex;
            align-items: flex-start;
        }
        .info-list li b { width: 120px; flex-shrink: 0; color: #0a3250; }

        /* 4. Highlight Box */
        .highlight-box {
            background: #fdfaf6;
            border: 1px dashed #d4a373;
            padding: 20px;
            border-radius: 10px;
            margin: 25px 0;
        }

        /* 5. Buttons - Call to Action */
        .btn-group {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-top: 30px;
        }

        .btn {
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 15px;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            font-size: 0.9rem;
            transition: 0.3s;
        }

        .btn-map { background: #0a3250; color: white; }
        .btn-call { background: #27ae60; color: white; }

        .btn:hover { transform: scale(1.05); box-shadow: 0 5px 15px rgba(0,0,0,0.1); }

        .quote {
            margin-top: 40px;
            font-family: 'Playfair Display', serif;
            font-size: 1.1rem;
            color: #0a3250;
            line-height: 1.4;
        }

        /* Mobile Responsive */
        @media (max-width: 480px) {
            .hero h1 { font-size: 1.8rem; }
            .btn-group { grid-template-columns: 1fr; }
            .info-list li { flex-direction: column; }
            .info-list li b { width: 100%; margin-bottom: 2px; }
        }
    </style>
</head>
<body>

    <section class="hero">
        <h1>Kỷ Niệm 15 Năm Ra Trường</h1>
        <span>NIÊN KHÓA 2008 - 2011</span>
    </section>

    <div class="container">
        <div class="intro">
            Chào các bạn, 15 năm - một khoảng thời gian đủ dài để mỗi chúng ta đều có những ngã rẽ riêng, những thành công và những tổ ấm nhỏ. Nhưng có một nơi vẫn luôn vẹn nguyên ký ức, đó là mái trường cấp 3 thân thương. Hãy cùng nhau quay ngược kim đồng hồ, trở về với những kỷ niệm rực rỡ nhất của tuổi trẻ!
        </div>

        <div class="info-section">
            <h2>THÔNG TIN CHƯƠNG TRÌNH</h2>
            <ul class="info-list">
                <li><b>Thời gian:</b> 8h00' ngày 11/05/2026</li>
                <li><b>Địa điểm:</b> Trường THPT Quang Bình</li>
                <li><b>Thành phần:</b> Toàn thể thành viên niên khóa 2008-2011 & Quý Thầy Cô.</li>
            </ul>
        </div>

        <div class="info-section">
            <h2>NỘI DUNG CHÍNH</h2>
            <ul class="info-list">
                <li>📍 Gặp mặt, thăm lại trường xưa.</li>
                <li>🎤 Tiệc tri ân thầy cô giáo và giao lưu văn nghệ.</li>
                <li>🎬 Xem clip tư liệu "15 năm ấy biết bao nhiêu tình".</li>
                <li>📸 Vinh danh và chụp ảnh lưu niệm.</li>
            </ul>
        </div>

        <div class="highlight-box">
            <p><b>Kinh phí dự kiến:</b> 300.000 VNĐ / người</p>
            <p style="font-size: 0.9rem; margin-top: 5px; color: #666;">
                Vui lòng xác nhận trước ngày <b>20/04/2026</b>
            </p>
        </div>

        <div class="quote">
            "Chúng ta không gặp nhau để khoe khoang thành tích, chúng ta gặp nhau để tìm lại chính mình của năm 18 tuổi."
        </div>

        <div class="btn-group">
            <a href="http://maps.google.com/?q=Trường+THPT+Quang+Bình" target="_blank" class="btn btn-map">
                📍 XEM VỊ TRÍ TRƯỜNG
            </a>
            <a href="tel:0559621686" class="btn btn-call">
                📞 GỌI TRƯỞNG BAN (THÀNH LUÂN)
            </a>
        </div>

        <p style="margin-top: 30px; font-weight: bold;
