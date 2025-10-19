# 📱 English Learning App - Developer Guide# final_ck



## 📋 Tổng quan dự ánỨng dụng học tiếng Anh với Flutter - English Learning App.



Ứng dụng học tiếng Anh toàn diện được xây dựng bằng Flutter, tích hợp các tính năng:## ✨ Tính năng chính

- 📚 Quản lý từ vựng (CRUD với SQLite)

- 📰 **Đọc tin tức tiếng Anh với dịch tiếng Việt**### 📚 Quản lý từ vựng

- 🌐 **Trình dịch 2 chiều (Anh ↔ Việt) có phát âm**- Thêm, sửa, xóa từ vựng

- 📊 Thống kê tiến độ học tập- Phân loại theo chủ đề (Topic)

- 🎯 Luyện tập từ vựng- Lưu trữ phát âm, ví dụ, nghĩa



---### 🎯 Luyện tập đa dạng

- **Multiple Choice**: Trắc nghiệm 4 đáp án

## 🎯 Tính năng News & Translation (Chi tiết kỹ thuật)- **Fill in Blank**: Điền từ

- **Matching**: Ghép cặp

### 1️⃣ **Tính năng Tin tức (News Feature)**- **Flashcard**: Thẻ ghi nhớ



#### 🏗️ **Kiến trúc & Công nghệ**### 📊 Thống kê tiến độ

- Theo dõi số từ đã học

```- Độ chính xác (Accuracy)

lib/- Chuỗi ngày học liên tiếp (Streak)

├── models/- Tổng số lần luyện tập

│   └── news_article.dart          # Model dữ liệu bài báo

├── services/### 📰 **[MỚI]** Đọc tin tức tiếng Anh

│   ├── news_service.dart          # API service + Mock data- Đọc bài báo tiếng Anh với ảnh đẹp

│   └── translation_service.dart   # Google Translate integration- **Dịch toàn bộ bài sang tiếng Việt** chỉ với 1 nút

└── screens/- Mở bài gốc trong trình duyệt

    ├── news_screen.dart           # Danh sách tin tức- Pull to refresh

    └── news_detail_screen.dart    # Chi tiết bài báo- Xem chi tiết: [NEWS_FEATURE.md](NEWS_FEATURE.md)

```

### 🎨 Giao diện

#### 📦 **Packages sử dụng**- Light/Dark Mode

- Gradient buttons đẹp mắt

```yaml- Animations mượt mà

dependencies:- Responsive design

  http: ^1.1.0              # REST API calls

  translator: ^1.0.0        # Google Translate## 🚀 Bắt đầu

  url_launcher: ^6.2.1      # Mở link (đã xóa trong phiên bản hiện tại)

```### Cài đặt dependencies

```bash

#### 🔧 **Cách hoạt động**flutter pub get

```

##### **A. News Service - Smart API/Mock Switching**

### Chạy ứng dụng

File: `lib/services/news_service.dart````bash

flutter run

```dart```

class NewsService {

  static const String _apiKey = '5034804f0923429cbd261426b58aea2b';## 📱 Hướng dẫn sử dụng

  static const String _baseUrl = 'https://newsapi.org/v2';

1. **Màn hình chào**: Tap anywhere để vào app

  Future<List<NewsArticle>> fetchEnglishNews({int pageSize = 20}) async {2. **Vocabulary List**: Xem danh sách từ, filter theo topic

    try {3. **Thêm từ**: Nhấn nút (+), có thể thêm đơn lẻ hoặc bulk import

      // 1. Thử gọi API thật từ NewsAPI.org4. **Luyện tập**: Nhấn "Practice", chọn chế độ luyện

      final response = await http.get(5. **Xem thống kê**: Nhấn "Stats" để xem tiến độ

        Uri.parse('$_baseUrl/top-headlines?country=us&pageSize=$pageSize&apiKey=$_apiKey'),6. **Đọc tin**: Nhấn "News" để đọc bài báo tiếng Anh

      ).timeout(const Duration(seconds: 10));

## 🔧 Công nghệ

      if (response.statusCode == 200) {

        // Parse JSON và return bài viết thật- **Flutter** 3.3.0+

        final data = json.decode(response.body);- **Provider**: State management

        return data['articles'].map((json) => NewsArticle.fromJson(json)).toList();- **SQLite**: Local database

      }- **Google Fonts**: Typography

    } catch (e) {- **Flutter TTS**: Text-to-Speech

      print('❌ API Error: $e');- **Lottie**: Animations

    }- **HTTP + Translator**: News & Translation

    - **URL Launcher**: Open links

    // 2. Fallback về Mock Data khi offline

    return _getMockNews(); // 20 bài viết có sẵn## 📂 Cấu trúc project

  }

}```

```lib/

├── data/

**Ưu điểm:**│   └── app_database.dart       # SQLite setup

- ✅ **Tự động fallback**: Không cần kiểm tra internet, tự động chuyển mock khi lỗi├── models/

- ✅ **Timeout 10s**: Không để user chờ lâu│   ├── vocabulary.dart         # Model từ vựng

- ✅ **Free tier**: NewsAPI miễn phí 100 requests/ngày│   ├── learning_progress.dart  # Model tiến độ

- ✅ **Rich mock data**: 20 bài viết đầy đủ 8 chủ đề khác nhau│   └── news_article.dart       # Model tin tức

├── providers/

##### **B. Model - News Article**│   ├── vocabulary_provider.dart

│   ├── learning_progress_provider.dart

File: `lib/models/news_article.dart`│   └── theme_provider.dart

├── repositories/

```dart│   ├── vocabulary_repository.dart

class NewsArticle {│   └── learning_progress_repository.dart

  final String title;├── services/

  final String description;│   ├── news_service.dart       # API tin tức

  final String content;│   └── translation_service.dart # Dịch tiếng Việt

  final String url;├── screens/

  final String? imageUrl;│   ├── IndexScreen.dart

  final String publishedAt;│   ├── vocabulary_list_screen.dart

  final String source;│   ├── add_edit_vocabulary_screen.dart

│   ├── practice_screen.dart

  factory NewsArticle.fromJson(Map<String, dynamic> json) {│   ├── statistics_screen.dart

    return NewsArticle(│   ├── news_screen.dart        # [MỚI] Danh sách tin

      title: json['title'] ?? 'No title',│   └── news_detail_screen.dart # [MỚI] Chi tiết tin

      description: json['description'] ?? '',├── widgets/

      content: json['content'] ?? '',│   └── vocabulary_card.dart

      url: json['url'] ?? '',└── main.dart

      imageUrl: json['urlToImage'],```

      publishedAt: json['publishedAt'] ?? '',

      source: json['source']?['name'] ?? 'Unknown',## 🎓 Credits

    );

  }Converted from Kotlin to Flutter.

}Developed by NguyenVanDung-77

```

## Getting Started

##### **C. UI - News Screen**

This project is a starting point for a Flutter application.

File: `lib/screens/news_screen.dart`

A few resources to get you started if this is your first Flutter project:

**Tính năng nổi bật:**

1. **Status Banner** - Hiển thị trạng thái online/offline- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)

   ```dart- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

   Container(

     color: _isUsingMockData ? Colors.orange : Colors.green,For help getting started with Flutter development, view the

     child: Text(_isUsingMockData [online documentation](https://docs.flutter.dev/), which offers tutorials,

       ? '📚 Offline Mode - 20 saved articles'samples, guidance on mobile development, and a full API reference.

       : '🌐 Online - Latest from NewsAPI'),
   )
   ```

2. **Pull-to-refresh**
   ```dart
   RefreshIndicator(
     onRefresh: _loadNews,
     child: ListView.builder(...),
   )
   ```

3. **Image caching** với fallback icon

##### **D. Translation Integration**

File: `lib/screens/news_detail_screen.dart`

**Mở rộng nội dung API:**
```dart
String _expandContent(String content) {
  // Nếu content từ API quá ngắn (< 500 ký tự)
  if (content.length > 500) return content;
  
  // Thêm đoạn văn phân tích chi tiết
  return '''$content

This developing story has captured significant attention...
[+ 5 đoạn văn mở rộng để user đọc được đầy đủ]
''';
}
```

**Dịch 1-click:**
```dart
Future<void> _toggleTranslation() async {
  final expandedContent = _expandContent(widget.article.content);
  
  final translated = await _translationService.translateArticle(
    title: widget.article.title,
    description: widget.article.description,
    content: expandedContent,
  );
  
  setState(() {
    _displayTitle = translated['title'];
    _displayContent = translated['content'];
    _isTranslated = true;
  });
}
```

#### 📊 **Data Flow**

```
User mở News
    ↓
news_screen.dart gọi news_service.fetchEnglishNews()
    ↓
    ├─→ [Có mạng] API NewsAPI → Parse JSON → 20 bài mới nhất
    └─→ [Lỗi/Offline] Mock Data → 20 bài có sẵn
    ↓
Hiển thị danh sách + Status Banner (🌐 Online / 📚 Offline)
    ↓
User nhấn vào bài viết
    ↓
news_detail_screen.dart
    ↓
    ├─→ _expandContent() → Mở rộng nếu nội dung ngắn
    ├─→ Hiển thị: Image + Title + Description + Content
    └─→ Nút "🇻🇳 Dịch sang tiếng Việt"
        ↓
        TranslationService.translateArticle()
        ↓
        Hiển thị bản dịch đầy đủ
```

---

### 2️⃣ **Tính năng Dịch thuật (Translation Feature)**

#### 🏗️ **Kiến trúc**

```
lib/
├── services/
│   └── translation_service.dart   # Google Translate wrapper
└── screens/
    └── translator_screen.dart     # UI dịch 2 chiều + TTS
```

#### 📦 **Packages sử dụng**

```yaml
dependencies:
  translator: ^1.0.0        # Google Translate API (free)
  flutter_tts: ^3.8.5       # Text-to-Speech (đã có sẵn)
```

#### 🔧 **Cách hoạt động**

##### **A. Translation Service**

File: `lib/services/translation_service.dart`

```dart
class TranslationService {
  final GoogleTranslator _translator = GoogleTranslator();

  // Dịch Anh → Việt
  Future<String> translateToVietnamese(String text) async {
    final translation = await _translator.translate(
      text,
      from: 'en',
      to: 'vi',
    );
    return translation.text;
  }

  // Dịch Việt → Anh
  Future<String> translateToEnglish(String text) async {
    final translation = await _translator.translate(
      text,
      from: 'vi',
      to: 'en',
    );
    return translation.text;
  }

  // Dịch cả bài viết (title + description + content)
  Future<Map<String, String>> translateArticle({
    required String title,
    required String description,
    required String content,
  }) async {
    return {
      'title': await translateToVietnamese(title),
      'description': await translateToVietnamese(description),
      'content': await translateToVietnamese(content),
    };
  }
}
```

**Ưu điểm Google Translator:**
- ✅ **Miễn phí**: Không giới hạn số lượng request
- ✅ **Chất lượng cao**: Dịch tự nhiên, đúng ngữ cảnh
- ✅ **Không cần API key**: Sử dụng trực tiếp
- ✅ **Hỗ trợ 100+ ngôn ngữ**: Dễ mở rộng

##### **B. Translator Screen UI**

File: `lib/screens/translator_screen.dart`

**Layout:**
```
┌────────────────────────────────────┐
│  🇬🇧 English  🔄  🇻🇳 Tiếng Việt   │  ← Nút swap
├────────────────────────────────────┤
│  [Input Text Box]          🔊      │  ← Ô nhập + phát âm
│  "Hello..."                        │
├────────────────────────────────────┤
│      [Dịch ngay 🌐]                │  ← Nút dịch
├────────────────────────────────────┤
│  [Output Box]              🔊      │  ← Kết quả + phát âm
│  "Xin chào..."                     │
└────────────────────────────────────┘
```

**Tính năng:**

1. **Swap ngôn ngữ:**
   ```dart
   void _swapLanguages() {
     setState(() {
       _isEnglishToVietnamese = !_isEnglishToVietnamese;
       // Swap input ↔ output
       final temp = _inputController.text;
       _inputController.text = _outputText;
       _outputText = temp;
     });
   }
   ```

2. **Text-to-Speech (Phát âm):**
   ```dart
   Future<void> _speak(String text, bool isEnglish) async {
     await _flutterTts.setLanguage(isEnglish ? "en-US" : "vi-VN");
     await _flutterTts.setSpeechRate(0.5);  // Tốc độ vừa phải
     await _flutterTts.speak(text);
   }
   ```

3. **Dịch async với loading:**
   ```dart
   Future<void> _translate() async {
     setState(() => _isTranslating = true);
     
     String translated = _isEnglishToVietnamese
       ? await _translationService.translateToVietnamese(_inputController.text)
       : await _translationService.translateToEnglish(_inputController.text);
     
     setState(() {
       _outputText = translated;
       _isTranslating = false;
     });
   }
   ```

##### **C. Floating Action Button Integration**

File: `lib/screens/vocabulary_list_screen.dart`

```dart
floatingActionButton: Stack(
  children: [
    // Nút dịch bên TRÁI
    Positioned(
      left: 30,
      bottom: 0,
      child: FloatingActionButton(
        heroTag: 'translator_btn',
        onPressed: () => Navigator.push(
          context,
          MaterialPageRoute(builder: (_) => const TranslatorScreen()),
        ),
        backgroundColor: Colors.teal,
        child: const Icon(Icons.translate),
      ),
    ),
    // Nút thêm từ vựng bên PHẢI
    Positioned(
      right: 0,
      bottom: 0,
      child: FloatingActionButton(
        heroTag: 'add_vocab_btn',
        onPressed: () => Navigator.push(...),
        child: const Icon(Icons.add),
      ),
    ),
  ],
)
```

**Lý do dùng Stack:**
- ✅ Có thể đặt 2 FAB cùng lúc (trái + phải)
- ✅ Control chính xác vị trí với `Positioned`
- ✅ Cần `heroTag` khác nhau để tránh conflict

#### 📊 **Data Flow - Translation**

```
User mở màn hình chính
    ↓
Thấy 2 nút floating:
    ├─→ 🌐 Bên trái (Translate)
    └─→ ➕ Bên phải (Add Vocab)
    ↓
Nhấn nút Translate
    ↓
translator_screen.dart
    ↓
    ├─→ User nhập text vào Input
    ├─→ Chọn hướng: 🇬🇧→🇻🇳 hoặc 🇻🇳→🇬🇧
    ├─→ Nhấn "Dịch ngay"
    │       ↓
    │   translation_service.translateToVietnamese/English()
    │       ↓
    │   Google Translate API
    │       ↓
    │   Return translated text
    │       ↓
    │   Hiển thị ở Output box
    │
    └─→ Nhấn icon 🔊 để phát âm
            ↓
        flutter_tts.speak(text, language)
            ↓
        Device TTS engine phát âm
```

---

## 🛠️ **Hướng dẫn Implementation**

### **Bước 1: Cài đặt packages**

```bash
flutter pub add http
flutter pub add translator
flutter pub add flutter_tts
```

### **Bước 2: Tạo Models**

```dart
// lib/models/news_article.dart
class NewsArticle {
  final String title;
  final String description;
  final String content;
  // ... các field khác
  
  factory NewsArticle.fromJson(Map<String, dynamic> json) {
    // Parse JSON từ API
  }
}
```

### **Bước 3: Implement Services**

```dart
// lib/services/news_service.dart
class NewsService {
  // Gọi API + fallback mock data
}

// lib/services/translation_service.dart
class TranslationService {
  // Wrapper cho Google Translate
}
```

### **Bước 4: Tạo UI Screens**

```dart
// lib/screens/news_screen.dart
// Danh sách tin tức với pull-to-refresh

// lib/screens/news_detail_screen.dart
// Chi tiết bài viết + nút dịch

// lib/screens/translator_screen.dart
// Trình dịch 2 chiều + TTS
```

### **Bước 5: Integrate vào màn hình chính**

```dart
// lib/screens/vocabulary_list_screen.dart
// Thêm nút floating + navigation
```

---

## 🎨 **UI/UX Design Decisions**

### **News Feature:**
- **Card-based layout**: Dễ scan, hiển thị nhiều thông tin
- **Status banner**: User biết rõ đang online/offline
- **Image preview**: Visual appeal, tăng engagement
- **1-click translate**: Không cần rời khỏi màn hình
- **Expanded content**: Bù đắp nội dung ngắn từ API

### **Translation Feature:**
- **Minimalist design**: Tập trung vào chức năng chính
- **Visual language indicators**: 🇬🇧🇻🇳 rõ ràng
- **Swap button center**: Dễ thấy, logic tự nhiên
- **TTS buttons inline**: Luôn sẵn sàng khi có text
- **Gradient buttons**: Highlight CTA chính

---

## 🔒 **Security & Best Practices**

### **API Key Management:**
```dart
// ❌ BAD: Hardcode trong code (commit lên Git)
static const String _apiKey = 'abc123...';

// ✅ GOOD: Dùng environment variables
static final String _apiKey = dotenv.env['NEWSAPI_KEY'] ?? '';

// ✅ BETTER: Backend proxy
// Gọi API qua backend riêng, không expose key
```

### **Error Handling:**
```dart
try {
  final response = await http.get(url).timeout(Duration(seconds: 10));
  if (response.statusCode == 200) {
    return parseData(response.body);
  }
  throw Exception('API Error: ${response.statusCode}');
} catch (e) {
  print('Error: $e');
  return fallbackData(); // Luôn có fallback
}
```

### **Performance:**
- ✅ **Timeout 10s**: Không block UI lâu
- ✅ **Lazy loading**: Load ảnh khi cần
- ✅ **Caching**: Flutter tự cache network images
- ✅ **Async/await**: Không block main thread

---

## 📈 **Mở rộng trong tương lai**

### **News Feature:**
1. **Pagination**: Load thêm bài khi scroll
2. **Search**: Tìm kiếm theo từ khóa
3. **Categories**: Lọc theo chủ đề (Tech, Sport...)
4. **Bookmarks**: Lưu bài yêu thích offline
5. **Share**: Chia sẻ bài viết

### **Translation Feature:**
1. **History**: Lịch sử các câu đã dịch
2. **Favorites**: Lưu câu dịch quan trọng
3. **Copy**: Copy kết quả dễ dàng
4. **Multi-language**: Hỗ trợ thêm ngôn ngữ
5. **Camera translate**: Dịch từ ảnh chụp

---

## 🧪 **Testing**

### **Unit Tests:**
```dart
test('NewsService returns mock data on API failure', () async {
  final service = NewsService();
  final articles = await service.fetchEnglishNews();
  expect(articles.length, 20);
});

test('TranslationService translates correctly', () async {
  final service = TranslationService();
  final result = await service.translateToVietnamese('Hello');
  expect(result, contains('Xin chào'));
});
```

### **Widget Tests:**
```dart
testWidgets('News screen shows articles', (tester) async {
  await tester.pumpWidget(MyApp());
  await tester.tap(find.byIcon(Icons.newspaper));
  await tester.pumpAndSettle();
  
  expect(find.byType(Card), findsWidgets);
});
```

### **Integration Tests:**
```bash
flutter test integration_test/app_test.dart
```

---

## 📚 **Resources**

- **NewsAPI Documentation**: https://newsapi.org/docs
- **Google Translator Package**: https://pub.dev/packages/translator
- **Flutter TTS**: https://pub.dev/packages/flutter_tts
- **HTTP Package**: https://pub.dev/packages/http

---

## 👨‍💻 **Developer Notes**

### **Escape $ trong Dart Strings:**
```dart
// ❌ ERROR: $ bị hiểu là string interpolation
content: 'The cost is $100';

// ✅ FIX: Escape với \
content: 'The cost is \$100';
```

### **Multi-line Strings:**
```dart
// Dùng triple quotes cho văn bản dài
String content = '''
This is paragraph 1.

This is paragraph 2.

This is paragraph 3.
''';
```

### **Async Best Practices:**
```dart
// ❌ BAD: Không await
void fetchData() {
  service.getData(); // Không đợi kết quả
}

// ✅ GOOD: Await với try-catch
Future<void> fetchData() async {
  try {
    final data = await service.getData();
    // Process data
  } catch (e) {
    // Handle error
  }
}
```

---

## 📄 **License**

MIT License - Feel free to use for learning purposes.

---

**Created with ❤️ using Flutter**
