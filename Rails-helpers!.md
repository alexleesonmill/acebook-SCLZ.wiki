# Helpers!

Similarly to capybara there are helpers that allow us to create methods that can be called in a spec file which are essentially short cuts.

The biggest difference is the syntax both within the file itself and how it is required.

Helpers are found with the helpers directory(found in the spec directory) and are standard ruby files (.rb)

### Helper syntax

Unlike the vanilla capybara helpers the method has to be wrapped in modules. i.e.

```ruby
#found in spec/helpers/authentication.rb

module Helpers
  module Authentication
    def register
      visit '/'
      click_link 'Register'
      fill_in 'Email', with: 'test@test.com'
      fill_in 'Password', with: 'Test123'
      fill_in 'Password confirmation', with: 'Test123'
      click_button 'Sign up'
    end

    def sign_in
      visit '/'
      click_link 'Sign In'
      fill_in 'Email', with: 'test@test.com'
      fill_in 'Password', with: 'Test123'
      click_button 'Log in'
    end
  end
end
```

### Require Syntax

The next big difference is how the helpers have to be required before being able to use them in the spec files.

For them to work we have to require them in the spec_helper.rb file, we don't need to require them in the rails_helper.rb file although having it here will not break anything.

Within the spec_helper file we need to use the following syntax:
```ruby
require_relative './helpers/authentication'
RSpec.configure do |config|

  config.include Helpers::Authentication, type: :feature

  end
```

Notice that we not only have to require the file in the helper but that we also need to write a config.include statement which includes the two modules that we wrapped our helper in.

### Calling the helper in a spec file

Now for the magic to happen! Once all of this is set up you should be able to call the helper exactly the same as in normal Capybara helpers i.e.

```ruby
scenario "User can't register with the same email" do
    register
    click_link 'Sign Out'
    visit '/'
    register
    expect(page).to have_content('Email has already been taken')
end
```



