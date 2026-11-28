# CAT-SOOP

## Accessing Classes

CAT-SOOP depends on Python and several other packages. Run `pip install -r requirements.txt` for all requirements.

CAT-SOOP can be installed with `sudo pip3 install catsoop`.

Run `catsoop configure` in order to setup the correct CAT-SOOP instance locally. 

Run `catsoop start` in order to start the instance and navigate to the courses section of http://localhost:7667 for instance in order to access the site.

CAT-SOOP creates `_logs/`, `_locks/` and `_cached/` in the data folder while it runs. They hold login, session and cache data, so they're gitignored and stay out of the repo.

## Credit

Powered by [CAT-SOOP] (https://catsoop.mit.edu/) v2021.9.0.dev1975+git.c35fc971 ("Foldex" development snapshot) on Python v3.7.3.

CAT-SOOP is [Free/Libre Software] (https://www.fsf.org/about/what-is-free-software), available under the terms of the GNU Affero General Public License, version 3.


