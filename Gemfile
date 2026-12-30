source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby file: '.ruby-version'

gem 'aws-sdk-s3', '~> 1'
gem 'ostruct'
gem 'bootsnap', '>= 1.1.0', require: false
gem 'jwt'
gem 'mime-types'
gem 'nokogiri', '>= 1.19.8'
gem 'puma', '~> 7.2'
gem 'rails', '~> 8.1.4.1'
gem 'rexml'
gem 'sentry-rails', '~> 6.0', '>= 6.0.0'
gem 'sentry-ruby', '~> 5.13'
gem 'tzinfo-data'

group :development, :test do
  gem 'byebug', platforms: [:mri, :mingw, :x64_mingw]
  gem 'dotenv-rails'
  gem 'rspec-rails', '>= 8.0.5'
  gem 'simplecov'
  gem 'simplecov-console'
end

group :development do
  gem 'guard-rspec', require: false
end
