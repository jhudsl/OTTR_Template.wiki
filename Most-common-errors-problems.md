
🚧 This is under construction! 🚧 

This guide will describe the most common OTTR errors and pitfalls and how to address them. 

### Finding info about errors: 

When you open a pull request, you should see a report like this: 

![](https://github.com/jhudsl/OTTR_Template/raw/main/resources/screenshots/gha-actions-error.png)

When you see an ❌ , click on the `Details` button to see the error message. We'll discuss the most common error messages here. 

## Google slides permissions fail:

_Error example:_
```
Error in png::readPNG(path, native = TRUE, info = TRUE) : 
  file is not in PNG format
Calls: local ... lapply -> FUN -> raster_dpi_width -> attr -> <Anonymous>
Execution halted
Error in Rscript_render(f, render_args, render_meta, add1, add2) : 
  Failed to compile <file_name>.Rmd
Calls: local ... <Anonymous> -> render_new_session -> Rscript_render
Execution halted
Error: bookdown::render_book() failed to render the output format 'bookdown::gitbook'.
Execution halted
```
_What does this mean?:_

Your Google Slides presentation you have tried to retrieve a slide from with `ottrpal::include_slide()` is not public. Your Google Slide document must be set to `Anyone with a link`. See [this article for more details.](https://support.wix.com/en/article/setting-permissions-for-google-drive-files-and-folders#:~:text=Settings%20Permissions%20for%20a%20Google,edit%20and%20comment%20as%20well.) The renders will fail if this is not set! See the [setting up images and graphics section](https://github.com/jhudsl/OTTR_Template/wiki/Setting-up-images-and-graphics) for more details. 

## Spell check/url check/quiz format fail:

## Merge conflict fail:
```
CONFLICT (modify/delete): <file_name> deleted in <branch_name> and modified in HEAD. Version HEAD of <file_name> left in tree.
```