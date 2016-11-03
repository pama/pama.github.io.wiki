create `app/helpers/bootstrap_helper.rb` and add:

``` ruby
module BootstrapHelper
  def bootstrap_class_for flash_type
    {
      success: "alert-success",
      error: "alert-error",
      alert: "alert-danger",
      notice: "alert-info"
    }[flash_type.to_sym] || flash_type.to_s
  end
  
  def bootstrap_glyphs_icon(flash_type)
    {
      success: "glyphicon-ok",
      error: "glyphicon-exclamation-sign",
      alert: "glyphicon-warning-sign",
      notice: "glyphicon-info-sign"
    }[flash_type.to_sym] || 'glyphicon-screenshot'
  end
    

  def flash_messages(opts = {})
    # TODO: <span class="glyphicon #{bootstrap_glyphs_icon(msg_type)}" aria-hidden="true"></span>
    flash.each do |msg_type, message|
      html = <<-HTML
        <div class="alert #{bootstrap_class_for(msg_type)} alert-dismissible fade in" role="alert">
          <button type="button" class="close" data-dismiss="alert" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
          <span class="sr-only">Error:</span>
          #{message}
        </div>
      HTML
            
      concat(html.html_safe)
      flash.clear
    end

    return nil
  end

  def nav_link(name, url, controller_name, &block)
    class_name = (params[:controller] == controller_name) ? 'active' : nil

    content_tag(:li, class: class_name) do
      link_to name, url, class: class_name, &block
    end
  end
end
```