# frozen_string_literal: true

source "https://rubygems.org"

ruby ">= 3.1"

gem "jekyll-theme-chirpy", "~> 7.4", ">= 7.4.1"

gem "html-proofer", "~> 5.0", group: :test

gem "logger"

platforms :windows, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

gem "wdm", "~> 0.2.0", platforms: :windows

group :jekyll_plugins do
  gem "jekyll-polyglot"
end
