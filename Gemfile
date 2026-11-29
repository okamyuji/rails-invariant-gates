# Dependabot の cooldown は Bundler の解決に渡らず、推移的な gem には効かないので、Bundler 自身の待機をかける
source "https://rubygems.org", cooldown: 3
# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem "rails", "~> 8.1.4"
# The modern asset pipeline for Rails [https://github.com/rails/propshaft]
gem "propshaft"
# Use trilogy as the MySQL adapter for Active Record
gem "trilogy", "~> 2.13"
# Use the Puma web server [https://github.com/puma/puma]
gem "puma", ">= 5.0"

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: %i[ windows jruby ]

group :development, :test do
  # See https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-debug-gem
  gem "debug", platforms: %i[ mri windows ], require: "debug/prelude"
  gem "rspec-rails", "~> 8.1"
  gem "brakeman", require: false
  gem "bundler-audit", require: false
  gem "rubocop-rails-omakase", require: false
  gem "flog", "~> 4.10", require: false
  # prism 2.0.0と2.1.0のRubyParserは、マルチバイト文字のコメントがあるとflogで落ちる（ruby/prism#4476）。
  gem "prism", ">= 1.9", "!= 2.0.0", "!= 2.1.0", require: false
end

group :test do
  gem "simplecov", "~> 1.3", require: false
  gem "evilution", "~> 1.6", require: false
end
