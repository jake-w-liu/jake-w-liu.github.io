source 'https://rubygems.org'

gem 'jekyll'

# Core plugins that directly affect site building
group :jekyll_plugins do
    gem 'jekyll-email-protect'
    gem 'jekyll-imagemagick'
    gem 'jekyll-link-attributes'
    gem 'jekyll-minifier'
    gem 'jekyll-regex-replace'
    gem 'jekyll-scholar'
    gem 'jekyll-sitemap'
    gem 'jekyll-terser', :git => "https://github.com/RobertoJBeltran/jekyll-terser.git"
end

# Gems the plugins above need at build time (outside :jekyll_plugins)
group :other_plugins do
    gem 'nokogiri'       # used by jekyll-link-attributes
    gem 'observer'       # used by jekyll-scholar
    gem 'ostruct'
end
