source 'https://rubygems.org'

gem 'jekyll'

# Core plugins that directly affect site building
group :jekyll_plugins do
    gem 'jekyll-3rd-party-libraries'
    gem 'jekyll-archives-v2'
    gem 'jekyll-cache-bust'
    gem 'jekyll-email-protect'
    gem 'jekyll-feed'
    gem 'jekyll-get-json'
    gem 'jekyll-imagemagick'
    gem 'jekyll-jupyter-notebook'
    gem 'jekyll-link-attributes'
    gem 'jekyll-minifier'
    gem 'jekyll-paginate-v2'
    gem 'jekyll-regex-replace'
    gem 'jekyll-scholar'
    gem 'jekyll-sitemap'
    gem 'jekyll-socials'
    gem 'jekyll-tabs'
    gem 'jekyll-terser', :git => "https://github.com/RobertoJBeltran/jekyll-terser.git"
    gem 'jekyll-toc'
    gem 'jekyll-twitter-plugin'
    gem 'jemoji'

    gem 'classifier-reborn'  # used for content categorization during the build
end

# Gems for development or external data fetching (outside :jekyll_plugins)
group :other_plugins do
    gem 'css_parser'
    gem 'observer'       # used by jekyll-scholar
    gem 'ostruct'        # used by jekyll-twitter-plugin
    # gem 'terser'         # used by jekyll-terser
    # gem 'unicode_utils' -- should be already installed by jekyll
    # gem 'webrick' -- should be already installed by jekyll
end

# Gems for al-folio plugins
group :al_folio_plugins do
    gem 'al_folio_core', '= 1.0.11'
    gem 'al_icons', '= 1.0.0'
    gem 'al_folio_cv', '= 1.0.0'
    gem 'al_folio_distill', '= 1.0.2'
    gem 'al_folio_upgrade', '= 1.0.3'
    gem 'al_folio_bootstrap_compat', '= 1.0.0'
    gem 'al_cookie', '= 1.0.0'

    gem 'al_analytics', '= 1.0.0'
    # NOTE (2026-11-11, GHSA-8474-xrp6-wh69 / CVE-2026-126080): the released
    # al_citations 1.0.1 pins activesupport < 8.0, but the only patched
    # activesupport releases are 8.0.5.2 / 8.1.4.1 (7.2 gets no patch), so
    # bundler cannot resolve a fixed activesupport from RubyGems. Upstream
    # main relaxed the constraint to < 9.0 in ef8ab02f but never cut a new
    # release, so track main at a pinned commit. Revert to the RubyGems
    # release once al_citations ships a version allowing activesupport 8.
    gem 'al_citations', git: 'https://github.com/al-org-dev/al-citations.git', ref: 'b55297f8613d550f4d54c59e11c7c8899d34376d'
    gem 'al_ext_posts', '= 1.0.1'
    gem 'al_img_tools', '= 1.0.2'
    gem 'al_search', '= 1.0.2'
    gem 'al_charts', '= 1.0.1'
    gem 'al_math', '= 1.0.1'
    gem 'al_comments', '= 1.0.0'
    gem 'al_newsletter', '= 1.0.0'
end
