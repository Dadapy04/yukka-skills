# QR Decode Instant
Screenshot QR from Yukka: decode immediately with zxing-cpp (installed): python3 -c "import zxingcpp;from PIL import Image;[print(r.text) for r in zxingcpp.read_barcodes(Image.open(PATH))]"
Do NOT try cv2/pyzbar/search first (23 Dec 2026 Ponyin QR took minutes, invite expired). Send plain link only, fast.
