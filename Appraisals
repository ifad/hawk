# frozen_string_literal: true

appraise 'am-7.0' do
  gem 'activemodel', '~> 7.0.0'
  gem 'json', '< 3' # FIXME: relax when Ruby 3.0 and 3.1 support is dropped
end

appraise 'am-7.1' do
  gem 'activemodel', '~> 7.1.0'
  gem 'json', '< 3' # FIXME: relax when Ruby 3.0 and 3.1 support is dropped
end

appraise 'am-7.2' do
  gem 'activemodel', '~> 7.2.0'
  gem 'json', '< 3' # FIXME: relax when Ruby 3.1 support is dropped
end

appraise 'am-8.0' do
  gem 'activemodel', '~> 8.0.0'
  gem 'json', '< 3' # FIXME: relax when an 8.0 release stops passing quirks_mode
end

appraise 'am-8.1' do
  gem 'activemodel', '~> 8.1.0'
end

appraise 'am-edge' do
  gem 'activemodel', git: 'https://github.com/rails/rails.git'
  gem 'activesupport', git: 'https://github.com/rails/rails.git'
end
