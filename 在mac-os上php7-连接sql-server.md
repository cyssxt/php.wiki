# 1、Install Php
refer：https://docs.microsoft.com/en-us/sql/connect/php/installation-tutorial-linux-mac?view=sql-server-2017#installing-the-drivers-on-macos-el-capitan-sierra-and-high-sierra
<pre><code>brew tap
brew tap homebrew/core
brew install php@7.2</code></pre>
## overwrite system php version 【No validation】
<pre><code>brew link --force --overwrite php@7.2</code></pre>
or
<pre><code>
vim ~/.bash_profile
# add below
export PATH="/usr/local/opt/php@7.2/bin:$PATH"
export PATH="/usr/local/opt/php@7.2/sbin:$PATH"
</code></pre>
# 2、Install the PHP drivers for Microsoft SQL Server
<pre><code>
sudo pecl install sqlsrv
sudo pecl install pdo_sqlsrv</code></pre>
# 3、Installing the Microsoft ODBC Driver for SQL Server on Linux and macOS
refer：https://docs.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server?view=sql-server-2017
<pre><code>/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew tap microsoft/mssql-release https://github.com/Microsoft/homebrew-mssql-release
brew update
brew install --no-sandbox msodbcsql@13.1.9.2 mssql-tools@14.0.6.0</code></pre>