## How does an application indicate that a movie is not found?
If the search queries do not match anything in the DB there will be 0 results. If an id is passed in that does not exist you get a 404. 

## How does the application confirm delete operations?
When you click the delete button it takes you to a details page and gives you another delete button to confirm your choice. 

In code:

 public ActionResult Delete(int? id)
        {
            if (id == null)
            {
                return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
            }
            Movie movie = db.Movies.Find(id);
            if (movie == null)
            {
                return HttpNotFound();
            }
            return View(movie);
        }

        // POST: Movies/Delete/5
        [HttpPost, ActionName("Delete")]
        [ValidateAntiForgeryToken]
        public ActionResult DeleteConfirmed(int id)
        {
            Movie movie = db.Movies.Find(id);
            db.Movies.Remove(movie);
            db.SaveChanges();
            return RedirectToAction("Index");
        }

## How do you create an Action Method whos name does not match the Action URL?
Add the [HttpPost, ActionName("ActionURL")] to the action method.