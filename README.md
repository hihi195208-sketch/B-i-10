<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Trang bài tập – Tin học 12</title>

    <style>
        body{
            font-family: Arial, sans-serif;
            background: #eef2f6;
            margin: 0;
            padding: 0;
        }

        /* --- HEADER CÓ THỂ CHÈN HÌNH --- */
        header{
            width: 100%;
            height: 220px;
            background-image: url('banner.jpg'); /* ← THAY LINK ẢNH TẠI ĐÂY */
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-shadow: 0 0 8px #000;
            font-size: 32px;
            font-weight: bold;
        }

        .container{
            width: 90%;
            margin: auto;
            padding: 20px 0;
        }

        .box{
            background: white;
            padding: 20px;
            margin-bottom: 25px;
            border-radius: 15px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        h2{
            color: #2c4fb4;
        }

        .title{
            font-size: 20px;
            font-weight: bold;
            margin-bottom: 10px;
            color: #333;
        }

        pre{
            background: #f4f4f4;
            padding: 12px;
            border-left: 4px solid #4a76e8;
            white-space: pre-wrap;
            word-wrap: break-word;
        }

        /* --- FOOTER --- */
        footer{
            margin-top: 40px;
            background: #4a76e8;
            padding: 15px;
            text-align: center;
            color: white;
            font-size: 16px;
        }
    </style>
</head>
<body>

<!-- ============ HEADER ============ -->
<header>
    TRANG BÀI TẬP – TIN HỌC 12
</header>

<div class="container">

    <!-- ======= LUYỆN TẬP 1 ======= -->
    <div class="box">
        <h2>Luyện tập 1 – Trang 61</h2>
        <div class="title">Đề bài:</div>
        <p>Viết đoạn mã tạo liên kết quay về trang chủ <b>CLB.html</b> trong trang <b>thong_tin.html</b>.</p>

        <div class="title">Bài giải:</div>
<pre>
&lt;!DOCTYPE html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
    &lt;meta charset="UTF-8"&gt;
    &lt;title&gt;Thông tin&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;h1&gt;Thông tin CLB&lt;/h1&gt;
    &lt;p&gt;Đây là trang thông tin về CLB của chúng ta.&lt;/p&gt;

    &lt;!-- Liên kết quay về trang chủ --&gt;
    &lt;a href="CLB.html"&gt;Quay về trang chủ&lt;/a&gt;

&lt;/body&gt;
&lt;/html&gt;
</pre>
    </div>

    <!-- ======= LUYỆN TẬP 2 ======= -->
    <div class="box">
        <h2>Luyện tập 2 – Trang 61</h2>

        <div class="title">Đề bài:</div>
        <p>Viết một trang web giới thiệu bản thân, có ít nhất 3 liên kết Facebook của ba bạn cùng lớp.</p>

        <div class="title">Bài giải:</div>
<pre>
&lt;!DOCTYPE html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
    &lt;meta charset="UTF-8"&gt;
    &lt;title&gt;Giới thiệu bản thân&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;

&lt;h1&gt;Giới thiệu bản thân&lt;/h1&gt;
&lt;p&gt;Xin chào! Tôi là Thảo Nhi, đây là một trang web giới thiệu về bản thân tôi.&lt;/p&gt;

&lt;h2&gt;Bạn cùng lớp&lt;/h2&gt;
&lt;ul&gt;
    &lt;li&gt;&lt;a href="https://www.facebook.com/share/16rVBAsduE/" target="_blank"&gt;Facebook của Hương Thảo&lt;/a&gt;&lt;/li&gt;
    &lt;li&gt;&lt;a href="https://www.facebook.com/share/1BYxLdNPLx/" target="_blank"&gt;Facebook của Khánh Vy&lt;/a&gt;&lt;/li&gt;
    &lt;li&gt;&lt;a href="https://www.facebook.com/share/17Ph3T6J5n/" target="_blank"&gt;Facebook của Phương Thy&lt;/a&gt;&lt;/li&gt;
&lt;/ul&gt;

&lt;/body&gt;
&lt;/html&gt;
</pre>
    </div>

    <!-- ======= VẬN DỤNG ======= -->
    <div class="box">
        <h2>Vận dụng – Trang 61</h2>

        <div class="title">Đề bài:</div>
        <p>Đặt liên kết từ tên câu lạc bộ trong bảng đến đoạn giới thiệu tương ứng dưới bảng.</p>

        <div class="title">Bài giải:</div>

<pre>
&lt;!DOCTYPE html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
    &lt;meta charset="UTF-8"&gt;
    &lt;title&gt;Lịch hoạt động công tác CLB&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;

&lt;h1&gt;Lịch hoạt động công tác CLB thể thao&lt;/h1&gt;

&lt;table&gt;
    &lt;tr&gt;
        &lt;th&gt;Tên câu lạc bộ&lt;/th&gt;
        &lt;th&gt;Lịch hoạt động&lt;/th&gt;
    &lt;/tr&gt;
    &lt;tr&gt;
        &lt;td&gt;&lt;a href="#club1"&gt;Câu lạc bộ A&lt;/a&gt;&lt;/td&gt;
        &lt;td&gt;Thứ Hai, Tư, Sáu – 18:00 - 20:00&lt;/td&gt;
    &lt;/tr&gt;
    &lt;tr&gt;
        &lt;td&gt;&lt;a href="#club2"&gt;Câu lạc bộ B&lt;/a&gt;&lt;/td&gt;
        &lt;td&gt;Thứ Ba, Năm – 16:00 - 18:00&lt;/td&gt;
    &lt;/tr&gt;
&lt;/table&gt;

&lt;h2 id="club1"&gt;Câu lạc bộ A&lt;/h2&gt;
&lt;p&gt;Địa điểm: Sân bóng XYZ&lt;/p&gt;
&lt;p&gt;Thành viên: 50&lt;/p&gt;
&lt;p&gt;Thành tích: Giải nhất năm 20XX&lt;/p&gt;
&lt;p&gt;Phí hội viên: 100.000đ/tháng&lt;/p&gt;
&lt;p&gt;Điện thoại: 0123 456 789&lt;/p&gt;

&lt;h2 id="club2"&gt;Câu lạc bộ B&lt;/h2&gt;
&lt;p&gt;Địa điểm: Bể bơi ABC&lt;/p&gt;
&lt;p&gt;Thành viên: 30&lt;/p&gt;
&lt;p&gt;Thành tích: HCV Hội thao Y&lt;/p&gt;
&lt;p&gt;Phí hội viên: 150.000đ/tháng&lt;/p&gt;
&lt;p&gt;Điện thoại: 0987 654 321&lt;/p&gt;

&lt;/body&gt;
&lt;/html&gt;
</pre>

    </div>
</div>

<!-- ============ FOOTER ============ -->
<footer>
    © 2025 – Trang bài tập Tin học 12 | Thiết kế bởi bạn
</footer>

</body>
</html>
