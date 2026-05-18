Client nhận về:

[Movie@3a1b2c3d, Movie@4f2e1a0b]

vì trong code đang trả về:

return movies.toString();

movies là List<Movie>. Khi gọi toString() trên List, Java sẽ gọi toString() của từng object Movie.

Nhưng class Movie chưa override toString(), nên Java dùng mặc định của Object, dạng:

TênClass@địa_chỉ_hash

Ví dụ:

Movie@3a1b2c3d

Nguyên nhân gốc rễ là phương thức getMovies() đang trả về String, không trả về List<Movie>. Vì vậy Spring không serialize object thành JSON, mà chỉ trả về chuỗi text bình thường.