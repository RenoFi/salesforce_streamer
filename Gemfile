source "https://rubygems.org"

gemspec

gem "byebug"
gem "irb"
gem "ostruct"
gem "rake"
gem "rspec"
gem "standard"

gem "openssl"

# eventmachine 1.2.7 doesn't compile on ruby 4.1 (Data_Wrap_Struct was removed).
# Fixed on master but unreleased. Drop this once a new version is published:
# https://github.com/eventmachine/eventmachine/issues/1032
gem "eventmachine", github: "eventmachine/eventmachine", ref: "e4f55083c576148e97c50cfdb6714b32eff224f6"
