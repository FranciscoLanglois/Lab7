# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

* Ruby version

* System dependencies

* Configuration

* Database creation

* Database initialization

* How to run the test suite

* Services (job queues, cache servers, search engines, etc.)

* Deployment instructions
#############################################################################################################################
* How to set up and run the app

```bash
bundle install
bin/rails db:setup
bin/rails server

System dependency: libvips
$ sudo apt install libvips

* Action Text sanitization has been manually verified:

Malicious script is blocked: Inserting <script>alert(1)</script> into the Trix editor does not trigger any alert on the appointment page.
