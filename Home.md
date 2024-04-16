### PHP
- https://github.com/piotrplenik/clean-code-php#use-the-same-vocabulary-for-the-same-type-of-variable
- https://github.com/alexeymezenin/laravel-best-practices
- https://rikkeisoft.github.io/sonar-rules/php.html
- https://laravel.com/api/6.x/Illuminate/Foundation/Testing/Concerns/MakesHttpRequests.html
- Kiểm tra nâng cấp php version
	+ https://www.sitepoint.com/quick-intro-phpcompatibility-standard-for-phpcs-are-you-php7-ready/
	+ Step:
		- composer require "squizlabs/php_codesniffer=3.*"
		- composer require phpcsstandards/phpcsutils:"^1.0"
		- cd /vendor/squizlabs/php_codesniffer/CodeSniffer/Standards => git clone https://github.com/PHPCompatibility/PHPCompatibility.git
	+ cmd run: ./vendor/bin/phpcs --standard=PHPCompatibility --extensions=php --runtime-set testVersion 8.0 <path> --report-full=<path>.txt


- Format byte
```
    function formatBytes($bytes, $precision = 2)
    {
        $units = array("b", "kb", "mb", "gb", "tb");
        $bytes = max($bytes, 0);
        $pow = floor(($bytes ? log($bytes) : 0) / log(1024));
        $pow = min($pow, count($units) - 1);
    
        $bytes /= (1 << (10 * $pow));
    
        return round($bytes, $precision) . " " . $units[$pow];
    }
```

- Đọc file sử dụng generator làm giảm memory
```
	$csvArrays = function () use ($pathName) {
            $file = fopen($pathName, 'r');
            if ($file) {
                while (!feof($file)) {
                    $row = fgetcsv($file, null, ",", "\"", "\"");
                    yield $row;
                }
            }
            fclose($file);
        };
	foreach ($csvArrays() as $line) {}
```

- Save file s3 thì sử dụng fopen thay cho file_get_content
(vì file_get_content sẽ lưu file vào bộ nhớ tạm làm tăng memory process xử lý)
```
	Storage::disk('s3')->put(CSV_WORK_DATA_ENGAGE_DIR . '/' . $fileName, fopen($filePath, 'r+'));
```

- get controller name: class_basename($request->route()->controller)
- get method name: $request->route()->getActionMethod()

