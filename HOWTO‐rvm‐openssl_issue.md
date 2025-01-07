HOW-TO: solve RVM Ruby OpenSSL Issue

When attempting to compile Ruby 3 with RVM on Ubuntu 24, you might encounter issues due to OpenSSL 3. Here are some steps to resolve the problem:

1. **Downgrade OpenSSL and libssl-dev**: As suggested in previous issues, downgrading the OpenSSL and libssl-dev packages can resolve the compilation issue. Use the following commands to downgrade:
   ```bash
   sudo apt install libssl-dev=1.1.1l-1ubuntu1.4 openssl=1.1.1l-1ubuntu1.4
   ```

2. **Install OpenSSL with RVM**: You can install OpenSSL using RVM's package manager and then specify the OpenSSL directory during the Ruby installation. Use these commands:
   ```bash
   rvm pkg install openssl
   rvm install ruby-3.0.0 --with-openssl-dir=$HOME/.rvm/usr
   ```

3. **Reinstall RVM**: If the above steps do not work, you might need to reinstall RVM. First, remove RVM and then reinstall it:
   ```bash
   rm -rf ~/.rvm
   curl -L https://get.rvm.io | bash -s stable
   ```

4. **Check RVM Version**: Ensure you are using the latest version of RVM. Update RVM to the latest version with:
   ```bash
   rvm get master
   ```

5. **Install Ruby**: After ensuring OpenSSL is compatible, proceed to install Ruby:
   ```bash
   rvm install ruby
   ```

These steps should help you compile Ruby 3 with RVM on Ubuntu 24, addressing the OpenSSL compatibility issues.